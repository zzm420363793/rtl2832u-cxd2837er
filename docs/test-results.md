# Test setup and results

## Setup

* Router: Airoha an7581 (OpenWrt/ImmortalWrt, kernel 6.18.52, aarch64)
* Stick: Astrometa `15f4:0131`, RTL2832U + CXD2837ER (frontend 1) + R828D
* Frontend used: `adapter0/frontend1` (the CXD), DVB-T2, 570 MHz, 8 MHz
* Modules: `dvb_usb_rtl28xxu` + `cxd2841er` built from the patched tree,
  `cxd2841er.skip_sleep=1` (default)
* Streaming: astra reading `/dev/dvb/adapter0/dvr0`, bitrate measured on the TS output
* Every access used `dvb-fe-probe` for lock status and a small demux reader for the
  TS; note that `dvb-fe-probe monitor` alone does not create a demux feed.

Note on tooling: `dvb-fe-probe` accepts `fe=` for `tune`/`monitor` but only
positional arguments for `signal`/`info` (`signal 0 1`).

## 1. Repeated open → tune → stream → close (the original failure)

```
for i in 1..6: open fe, tune 570MHz, read 5 s of TS, close
```

| Round | Lock | Bitrate |
|---|---|---|
| 1 | yes | 13.42 Mbps |
| 2 | yes | 13.19 Mbps |
| 3 | yes | 13.88 Mbps |
| 4 | yes | 13.93 Mbps |
| 5 | yes | 13.55 Mbps |
| 6 | yes | 13.71 Mbps |

6/6, `i2c err = 0`. Before the patch round 2 failed on the first register write
(`reg 0x69`, `-11`) and the whole session was dead.

## 2. Fast rotation (stress)

10 rounds, 2 s streaming each, 300 ms gap between close and the next open: 10/10,
~12.9 Mbps, no stall, no `-11`.

## 3. Frequency scan

Frequencies 474, 490, 506, 522, 538, 554, 570, 586 MHz (DVB-T2, 8 MHz):

```
8/8 success:true, i2c err = 0
```

Before the patch: every second frequency failed.

## 4. Vendor-style usage (single open, repeated retune)

One open, then 6 retunes without closing the frontend: 6/6, 14.2–15.4 Mbps — the
same shape as the Windows BDA graph.

## What appears in the log

```
cxd2841er: init_tc skipped (chip alive, state=3)
```

at `dev_dbg` level on the 2nd and later opens — this is the intended fast path.
With `skip_sleep=0` the old (failing) behaviour comes back, which is useful for
confirming the diagnosis.

## 5. CXD2837ER SLVX wake after reboot (R13, an7583, 4 sticks on one hub)

Setup: 4 × Astrometa `15f4:0131` on one hub, an7583 router, kernel 6.18.52,
`dvb-usb-rtl28xxu.ko` = `691d9b6d` (R13 patch 1000 applied on top of 999).

| Scenario | FE0 | FE1 | FE2 | FE3 | Wake log |
|---|---|---|---|---|---|
| Cold boot (router + hub unplugged 30 s) | OK | OK | OK | OK | 1-2.1 woken, others try0 |
| Soft reboot (user) | OK | OK | OK | OK | 1-2.1 woken, others try0 |
| Soft reboot (`reboot` remotely) | OK | OK | OK | OK | 1-2.1 woken, others try0 |

Representative dmesg:

```
dvb_usb_rtl28xxu 1-2.1:1.0: CXD2837ER try=0 SLVT silent, waking via SLVX
dvb_usb_rtl28xxu 1-2.1:1.0: CXD2837ER woken via SLVX
dvb_usb_rtl28xxu 1-2.1:1.0: CXD2837ER found
usb 1-2.1: DVB: registering adapter 0 frontend 0 (Sony CXD2837ER DVB-T/T2/C demodulator)...
dvb_usb_rtl28xxu 1-2.2:1.0: CXD2837ER found
dvb_usb_rtl28xxu 1-2.3:1.0: CXD2837ER found
dvb_usb_rtl28xxu 1-2.4:1.0: CXD2837ER found
```

`try=0 SLVT silent → woken` takes ~122 ms. Before R13 a soft reboot left 2/4
(the R2 driver), and the earlier R11 attempt left 1/4 after cold boot.

User-space diagnosis that established the sequence: unbind a failed stick, use
`usbfs` `CMD_I2C_WR`/`CMD_I2C_RD` to confirm SLVT reads `0xff` while SLVX reads
`0xb1`, then write SLVX `0x15=0`, `0x17=0`, `0x02=0`, pulse SLVT SW reset
(`0x10=1/0x13=0/0x14=0/0x10=0`), poll `0xfd` → `0xb1` immediately.
Control experiment: clearing `0x15/0x17` alone never revived SLVT; the
`0x02=0` clear plus SW-reset pulse is the decisive part.
