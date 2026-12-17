# RTL2832U + CXD2837ER (Astrometa DVB-T2, `15f4:0131`) — Linux driver fixes

Fixes for a class of failures on the dual-demod Astrometa stick that enumerate as
`RTL2832U` (USB bridge, I2C `0x10`) + `CXD2837ER` (slave demod, SLVT `0x6c` /
SLVX `0x6d`) + `R828D` tuner (I2C `0x1a`, 8-bit write `0x3a`).

The patch targets kernel **6.18.x** (`rtl28xxu` + `cxd2841er`) and was developed and
verified against an OpenWrt/ImmortalWrt 6.18.52 tree on an Airoha **an7581** router,
streaming with astra.

```
patches/979-media-cxd2837er-session-fixes.patch
```

## Symptoms

* The **first** open → tune → stream → close cycle works fine (14–15 Mbps).
* The **next** open fails on the very first register write (`reg 0x69`) with
  `-EPIPE` / `-11`, and every transfer in that session fails too.
* A channel scan therefore fails on **every other frequency**.
* Only a physical power removal (USB re-plug, 20–30 s) or a module reload with a
  GPIO0 power cycle brings the demod back.
* Sometimes the frontend locks (signal/SNR look fine) but the TS carries **zero**
  bytes, with no I2C error at all.

## Root causes

1. **TS output is not stopped before the TS route is torn down.**
   `rtl28xxu_frontend_ctrl(fe, 0)` disabled the RTL2832U TS path
   (`slave_ts_ctrl(..., 0)`) while the CXD2837ER was still pushing TS into a pin
   nobody read. Its output FIFO fills up, the chip wedges internally, and every
   later register access stalls (`-EPIPE` → `-EAGAIN` → `-11`).

2. **The frontend driver powers the demod down on close, and the chip does not
   come back.** After `cxd2841er` runs `active_t2_to_sleep_tc()` the I2C block
   stops answering; only a real power removal revives it. A short GPIO0 pulse is
   not enough on this board. The following open then runs the full cold-init
   sequence (several hundred register writes) against a chip that is either
   asleep or still busy — and it stalls wholesale.

3. **Toggling the RTL2832U I2C repeater (`0x0111`) around every CXD transfer is
   the wrong fix.** It does make TS flow at first, but a single tune re-writes the
   repeater hundreds of times and eventually wedges the RTL2832U I2C engine: the
   CXD holds SCL/SDA busy and only a 30 s power removal recovers it. The vendor
   Windows stack (`AMDVBT2USB.sys` + `AMDVBT2BDA.sys`, fully disassembled) **never
   writes `0x0111` at all** — its I2C helper just retries a stalled control
   transfer up to three times. The repeater should only be pulsed to un-stick a
   stalled engine, never left open (leaving it open routes later tuner writes to
   the CXD, which produces the "locks but zero bytes" symptom).

## What the patch changes

`drivers/media/dvb-frontends/cxd2841er.c`

* `skip_sleep=1` (new module parameter, default on): `cxd2841er_sleep_tc()` keeps
  the chip powered and leaves `state` at `ACTIVE_TC`, so TS output can be stopped
  cleanly and the chip stays reachable.
* `cxd2841er_init_tc()` skips the cold-init sequence when the chip is still alive
  (`state == ACTIVE_TC/ACTIVE_S`) and lets `set_params` take the retune path —
  which is what the vendor BDA driver does when it switches channels without
  closing the graph.
* I2C error logging is rate-limited (`dev_warn_ratelimited`), so a dead chip no
  longer fills the dmesg ring buffer in under a minute.

`drivers/media/usb/dvb-usb-v2/rtl28xxu.c`

* `rtl28xxu_cxd_ts_off()`: before `slave_ts_ctrl(..., 0)`, write
  `0xc3 = 0x01` (SLVT bank 0) to stop the CXD's TS output. This is the fix for
  cause 1.
* `rtl28xxu_i2c_xfer()` is split into a retry wrapper + `rtl28xxu_i2c_xfer_do()`.
  On `-EPIPE` / `-ETIMEDOUT` it pulses the repeater (open → 1 ms → close) and
  retries up to `i2c_retry` (default 3) with backoff. This is the vendor policy
  and the fix for cause 3.
* `rtl28xxu_cxd_gpio_reset()`: the GPIO0 power-cycle that used to be inlined in
  probe is now a helper with a configurable `cxd_reset_ms` (default 50 ms).
* CXD probe: open the repeater, select SLVT bank 0, read chip ID `0xb1`, retried
  three times — a cold boot no longer loses the frontend registration.
* `cxd_reset_on_open` (default 0): power-cycle the CXD on every frontend open.
  Only needed when the frontend is allowed to power the chip down
  (`cxd2841er.skip_sleep=0`).

### Module parameters

| Module | Parameter | Default | Meaning |
|---|---|---|---|
| `cxd2841er` | `skip_sleep` | `1` | Do not power the CXD down on close |
| `dvb_usb_rtl28xxu` | `i2c_retry` | `3` | Retries for stalled I2C transfers |
| `dvb_usb_rtl28xxu` | `cxd_reset_ms` | `50` | GPIO0 power-off time while probing |
| `dvb_usb_rtl28xxu` | `cxd_reset_on_open` | `0` | GPIO0 power-cycle on every open |

## Applying

OpenWrt / ImmortalWrt (kernel 6.18 target):

```sh
cp patches/979-media-cxd2837er-session-fixes.patch \
   target/linux/<target>/patches-6.18/
make target/linux/{clean,compile}
```

Vanilla kernel tree:

```sh
patch -p1 -d /path/to/linux-6.18 < patches/979-media-cxd2837er-session-fixes.patch
```

Make sure no other `rtl28xxu` / `cxd2841er` CXD patches are applied on top — the
earlier attempts (per-transfer repeater toggling, "keep the gate open" tweaks)
conflict with this one and reintroduce the wedge.

## Verified behaviour

All runs on the an7581 test router (`dvb-fe-probe` + a demux feed, `i2c err = 0`
throughout):

| Scenario | Result |
|---|---|
| 6 × open → tune → stream → close | 6/6 OK, 13.19–13.93 Mbps |
| 10 × fast rotation (2 s stream, 300 ms gap) | 10/10 OK, ~12.9 Mbps |
| Scan 8 frequencies, 474–586 MHz | 8/8 locked |
| 1 × open + 6 retunes (vendor-style) | 6/6 OK, 14.2–15.4 Mbps |

`init_tc skipped (chip alive)` appearing in the log at `dev_dbg` level is expected
and is the fast path, not an error.

## Notes

* `docs/root-cause.md` — detailed analysis, including what the Windows vendor
  driver does and does not do.
* `docs/test-results.md` — the measurement setup and raw result lines.
* The CXD2837ER is picky about power: after a hard wedge (e.g. a previous driver
  that left the engine stuck) the stick may need to be physically unplugged for
  20–30 s. `uhubctl` VBUS toggles are not a reliable substitute on every hub.
* Patch licence: GPL-2.0 (kernel code), see `LICENSE`.

---

## Additional patch: GPIO2 reset rescue for wedged CXD2837ER (R2, 2026-12-17)

`patches/999-media-rtl28xxu-cxd-gpio2-reset.patch` (md5 `5568a42713c1e4e59b6d870e4e28d453`)

A CXD2837ER whose RESET line (wired to RTL2832 GPIO2/bit2, active low) powers up
held in reset stays wedged on I2C (`id = 0xff`) until the stick is unplugged.
The stock `rtl28xxu` driver only cycles GPIO0, never GPIO2.

* R2 issues one clean GPIO2 reset pulse **inside the CXD probe retry loop only
  after the first two normal probes fail (`i == 2`)**.  Healthy sticks answer on
  try 0 and never see the pulse (R1 pulsed unconditionally from
  `slave_power_cycle()` and wedged odd ports of a 4-stick hub).
* Module parameters: `cxd_gpio2_reset` (default `1`), `cxd_gpio2_ms` (default `50`).
* Verified on an7583 with 4 sticks on one hub: adapter0..3 all enumerate
  (chip ID `0xb1` OK), repeated reloads do not regress.
* Full patched file for reference: `reference/rtl28xxu-gpio2-final.c`
  (md5 `5d6cc0aa45a05f26dc3c13c6301aea0e`).

Apply order: works alongside `979-media-cxd2837er-session-fixes.patch`
(no overlapping hunks; apply 979 first, then 999).
