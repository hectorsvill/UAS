# Matrix 1S 3-inch

Status: On the bench

1S 3-inch build on a HappyModel Crux3 3in Toothpick Frame, with RCINPOWER 1203 11500KV motors, a BETAFPV Matrix 1S AIO with integrated ExpressLRS, and a DJI O4 Air Unit.

| Spec | Detail |
| --- | --- |
| Status | On the bench. Build doc started 2026-12-11; parts chosen |
| Frame | HappyModel Crux3 3in Toothpick Frame |
| Motors | RCINPOWER 1203 11500KV |
| FC/ESC | BETAFPV Matrix 1S AIO |
| VTX | DJI O4 Air Unit |
| RX | ExpressLRS (integrated in Matrix 1S AIO) |
| Battery | 1S |
| Props | TBD |
| AUW | TBD. I will weigh it before the first flight. On a recreational flight, 250 g (0.55 lb) or less means I don't register or broadcast Remote ID. More than 250 g means I register, mark, and broadcast, or fly at a FRIA. |
| Operating mode | Recreational by default. I only fly this aircraft under Part 107 for a project. |
| Remote ID | TBD. If I fly it recreationally at 250 g (0.55 lb) or less, I don't register it and don't broadcast Remote ID. If it weighs more than 250 g, I register it, mark the registration number on the outside, and broadcast with built-in Standard Remote ID or a module, unless I fly at a FRIA, stay inside the boundary, and keep it in sight. Under Part 107 I register and broadcast at any weight. |
| Betaflight config | See Betaflight & ESC setup and Full CLI config below. Link `configs/betaflight/matrix-1s/` here once a dump exists |
| Brain note | The full parts list with prices lives in my private notes |

## Firmware

Betaflight version and target: TBD. Build options: TBD.

## Betaflight & ESC setup

Recorded <YYYY-MM-DD>.

### Firmware

- Betaflight <version>, target <TARGET>
- Build options: TBD
- Full chip erase: TBD

### Board alignment and motor remap

- Board orientation: TBD
- Motor resources: TBD
- Props-in or props-out: TBD

### Ports

| Port | Setting |
| --- | --- |
| USB VCP | TBD |
| UART1 | TBD |
| UART2 | TBD |

### Modes

- Arm on AUX1 (TBD)
- Other modes: TBD

### VTX

- Model: DJI O4 Air Unit
- Band / channel / power: TBD
- Control: TBD
- Power source: TBD

### CPU load

TBD. If the OSD shows CPU overload, lower `pid_process_denom` and check `status`.

### Rates

TBD. See PIDs & rates below.

### ESC

- Firmware and layout: TBD
- Motor directions: TBD
- `motor_poles = TBD`

### Bidirectional DShot

TBD. After enabling, check with `dshot_telemetry_info`.

### Still to do

- TBD

## Next steps

Remaining setup is listed under Betaflight & ESC setup.

## Photos

I'll add photos in the `images/` folder next to this README and link them with relative paths. Each image stays under ~1 MB, with location EXIF removed. I don't add GPS map or coordinate OSD screenshots.

Planned filenames:

- `images/matrix-1s-front.jpg` and `images/matrix-1s-right.jpg` at the top of this page
- `images/matrix-1s-back.jpg` and `images/matrix-1s-left.jpg` in this section

## Parts list (copy/paste)

Caption I can paste to Instagram or X:

```text
Matrix 1S 3-inch
Frame: HappyModel Crux3 3in Toothpick Frame
FC/ESC: BETAFPV Matrix 1S AIO
Motors: RCINPOWER 1203 11500KV
RX: ExpressLRS (integrated in Matrix 1S AIO)
VTX: DJI O4 Air Unit
Firmware: TBD
Battery: 1S
Props: TBD
#fpv #fpvdrone #toothpick #1s #3inchfpv #dji #o4 #betaflight #expresslrs
```

## Build log

- 2026-12-11: Build doc started, parts chosen.
- 2026-12-17: Frame corrected to the HappyModel Crux3 3in Toothpick Frame (was listed as FPVCycle TP3).

## Links

- TBD

## PIDs & rates

PIDs are Betaflight defaults (untuned) unless noted. Rates: TBD.

Dump current values. Betaflight CLI `get` does a substring match, so these work:

```
profile 0
get p_
get i_
get d_
get f_
get d_max
rateprofile 0
get rc_rate
get srate
get expo
get rates_type
```

`diff profile` and `diff rates` show only changed values.

Current PID/rates diff:

```
# PIDs: defaults (paste diff profile here after tuning)
# paste diff rates here
```

## Full CLI config

Reproduce this config from a fresh Betaflight flash of the same target (after defaults). `defaults` is not needed after a full chip erase. `acc_calibration` is board-specific, so recalibrate the accelerometer instead of pasting it.

```
# paste CLI commands here
save
```
