# Root cause analysis — RTL2832U + CXD2837ER on Linux

Hardware: Astrometa DVB-T2 stick, `VID_15F4&PID_0131`. Windows 10 with the vendor
package (`AMDVBT2_Setup_200917.exe`) scans and plays DVB-T without issues, so the
hardware is good and the failures are purely driver-side.

```
USB ── RTL2832U (bridge, I2C 0x10, demod 0x0120/0x0111)
         ├── CXD2837ER   slave demod, SLVT 0x6c / SLVX 0x6d
         └── R828D       tuner, I2C 0x1a (8-bit write 0x3a)
```

## 1. TS teardown order (the "every other tune fails" bug)

`dvb_usb_fe_init()` calls `frontend_ctrl(fe, 1)` before `fe->ops.init`, and on close
`fe->ops.sleep` before `frontend_ctrl(fe, 0)`. Upstream `rtl28xxu` implements the
CXD path of `frontend_ctrl(fe->id == 1)` as a single
`pdata->slave_ts_ctrl(dev->i2c_client_demod, onoff)`.

On close that means: the RTL2832U stops reading the slave TS **while the CXD2837ER
is still driving its TS output**. The output FIFO fills, the chip wedges
internally, and from then on every register access stalls:

```
cxd2841er: i2c wr failed=-32 addr=6c reg=69 len=2
```

`-EPIPE` from the control pipe is converted to `-EAGAIN` (`-11`) by
`rtl28xxu_i2c_xfer`, which is exactly the error seen in the field. The chip is not
damaged — it only needs the TS pin to be released in the right order.

Fix: write `0xc3 = 0x01` on SLVT bank 0 (disable TS output) **before**
`slave_ts_ctrl(..., 0)`.

## 2. Power-down on close leaves the I2C block dead

After `cxd2841er_active_t2_to_sleep_tc()` the CXD stops answering on I2C. On this
board a short GPIO0 pulse is not enough to bring it back; only a real power removal
works (measured: 20–30 s unplugged is reliable, `uhubctl` VBUS toggles on the test
hub were not).

The next open then runs `cxd2841er_init_tc()`, i.e. several hundred register writes
against a chip that either ignores them or is busy — either way the whole sequence
stalls. Worse, `_shutdown_to_sleep_tc()` has a state guard: it only performs the
full reset when `state == STATE_SHUTDOWN`, so a session that died mid-sleep leaves
`STATE_SLEEP_TC` and the reset is silently skipped.

Fix: `skip_sleep=1` keeps the chip powered on close (TS output is still disabled,
so nothing keeps streaming) and `init_tc` short-circuits when the chip is alive, so
the next open takes the retune path instead of the cold-init path.

## 3. I2C repeater handling — what the vendor driver actually does

The CXD hangs behind the RTL2832U I2C repeater (demod register `0x0111`):

| Value | Effect |
|---|---|
| `0x18` | host I2C master routed to the external pins (CXD reachable) |
| `0x10` | routed back to demod/tuner side |

The first attempt at fixing this toggled `0x0111` around *every* CXD transfer. It
works for the first tune, but one tune re-writes the repeater hundreds of times and
eventually wedges the RTL2832U I2C engine — the CXD then holds SCL/SDA busy and only
a 30 s power removal recovers it. A second attempt ("open the gate once and leave it
open") is worse: later tuner writes (`0x3a`) silently land on the CXD, the frontend
still reports lock, and the TS carries zero bytes with no I2C error at all.

Static disassembly of the vendor stack (`AMDVBT2USB.sys`, `AMDVBT2BDA.sys`, BDA
`64.6.427.2017`, USB `64.0001.0106.2011`) shows:

* **No write to `0x0111` anywhere.** The rdata script tables contain
  `55 00 00 00 02 11 01` and `69 ... 11 01`, which look like `0x0111` writes but are
  CXD register payloads, not repeater access.
* Its I2C helper issues the USB control transfer and retries a stalled transfer up
  to **three times** before giving up.
* USB command codes used: `0x300` / `0x310` (read), `0x600` / `0x610` (write).
* The BDA graph keeps the frontend open and only retunes on channel change; it does
  not close/reopen the demod per tuning step.

So the vendor policy is: leave the repeater alone, retry stalled transfers. The
patch does that, and pulses the repeater (open → 1 ms → close) only as a stall
recovery, because re-issuing the transfer alone does not un-stick the engine.

## 4. Probe path

`rtl28xxu` probes the R828D first, then tries MN88472/MN88473, and only then the
CXD. After the failed MN8847x probes the repeater is usually closed, so the first
CXD control transfer stalls and the frontend is never registered — observed as
"works after a hot plug, fails on cold boot".

Fix: open the repeater, select SLVT bank 0 (`0x00 = 0x00`), read chip ID `0xfd`
(expect `0xb1`), retried three times.

## 5. Things that did not help

* Toggling `0x0111` per transfer (see above).
* Forcing `priv->state = STATE_SHUTDOWN` before the wake-up path: the demod still
  locks but the TS output configuration is lost → "locked, 0 bytes".
* `uhubctl` / GPIO0 power pulses shorter than ~20 s: the chip does not recover.
* Increasing the probe power-off time beyond ~200 ms: no additional benefit once the
  TS teardown order is correct.

## 6. Soft reboot leaves CXD2837ER in SLVX shutdown (R13)

After a warm reboot (`reboot`) some CXD2837ER sticks come back silent on their
SLVT port (`0x6c`, wire `0xd8`) while the SLVX port (`0x6d`, wire `0xdc`) still
answers `0xb1`.  The chip is in the `cxd2841er` shutdown state (SLVX registers
`0x15`/`0x17` = 1): powered, but its oscillator/demod is gated.  Neither a
GPIO0/GPIO2 power cycle nor a module reload revives it; only a cold power
cycle does.  On a 4-stick hub a warm reboot left 2/4 (earlier driver attempts
1/4), cold boot 4/4.

Wake path that works (user-space and driver verified):

1. Open the RTL2832U I2C repeater (`gate_ctl(d, 1)`).
2. Write SLVX `0x15=0`, `0x17=0`, `0x02=0` (clear shutdown/oscillator gates).
3. Pulse SLVT SW reset: `0x10=1`, `0x13=0`, `0x14=0`, `0x10=0`.
4. Poll SLVT register `0xfd` for `0xb1` (10 × 50 ms; measured ~122 ms).

Two non-obvious details that made earlier attempts fail even though the wake
function printed "woken":

* **Wire format.** `CMD_I2C_WR` to SLVX must send the native 2-byte payload
  `[reg, val]` (`wValue = (reg << 8) | 0xdc`).  A 1-byte payload (register only
  in `wValue`) works for register reads and for simulated sleep, but on a real
  shutdown state the SLVX control registers are not written.
* **Timing/order.** The wake must run after the I2C gate is open, and the driver
  must poll for `0xb1` instead of immediately re-reading the ID (oscillator
  start-up races).  Wake only when SLVT is silent (`id == 0xff`) on tries 0..1;
  try 0 success on healthy sticks never reaches it.

The sequence is issued with plain USB vendor transfers (`rtl28xxu_ctrl_msg`),
not `i2c_transfer()` on `d->i2c_adap`: during `read_config()` the adapter is not
ready yet, and an `i2c_transfer()`-based wake wedged the box in a reboot loop on
cold boot.
