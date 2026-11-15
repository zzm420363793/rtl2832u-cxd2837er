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
