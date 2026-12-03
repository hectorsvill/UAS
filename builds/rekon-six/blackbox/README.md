# Rekon5 Lite 6S blackbox logs

Flight-log notes and charts for this build. I keep the raw `.bbl` files on my computer, not in this repo. Betaflight writes a DeviceUID (the flight controller's unique MCU id) into the log header, so I'm not checking the dumps in. GPS position frames were off in this dump (`blackbox_disable_gps`), and there were no lat/lon columns, but the DeviceUID is enough reason to leave the raw file out of a public repo.

## Sessions

| Date | Time (ET) | Local file | Flights / duration | PIDs | Key findings | Actions |
| --- | --- | --- | --- | --- | --- | --- |
| 2026-12-03 | Clock time not in the log header | `2026-12-03_rekon5.bbl` (local only; 8 MB flash dump, four sessions) | Log 2: 55.6 s flight. Log 4: 42.2 s flight. About 98 s total. Log 1 empty, log 3 a 0.8 s ground arm | Stock simplified (all 100). Roll 45/80/30, pitch 47/84/34, yaw 45/80/0, D max 30/34/0, feedforward 0. RPM filter on | Jello is mechanical, not the tune. Unfiltered gyro noise tracks motor RPM; filters bring that motor-harmonic noise down to under 1 deg/s, with no oscillation. Rear motors about 15% harder than the front at hover. Peak current 42–47 A vs the 40 A ESC. Pack sagged to about 3.0 V/cell on punches. No failsafe. GPS fix and home from the start (flags only; no coordinates in the log). `debug_mode` 96 (CHIRP), not GYRO_SCALED. Hard tumble around 18 s in log 4, recovered. Log 4 ends when the flash filled | Fix or replace the O4 Lite case press nuts, add damping or a TPU mount, and make sure nothing moves. Fresh props, check prop nuts and motor bells. Move the battery forward a bit. Erase the flash, set `debug_mode = GYRO_SCALED` if I want a gyro debug capture, fly the same way, and compare |

## 2026-12-03

One 8 MB flash dump (the chip was full). Firmware was Betaflight 2026.6.2, target `SPEEDYBEEF405AIO`, craft name `Rekon5`. The log header datetime was unset (`0000-01-01`), so I don't have flight clock times from the file.

Sessions in the dump:

- Log 1: empty (0 frames). Disarmed with the switch, clean end.
- Log 2: 55.6 s flight, used pack (about 22.87 V at the start, 3.81 V/cell). Disarmed with the switch, clean end.
- Log 3: 0.8 s on the ground with a fresh pack (about 24.6 V). Throttle never left 1000. Disarmed with the switch, clean end.
- Log 4: 42.2 s flight on that fresh pack (about 24.6 V at the start, 4.10 V/cell). No clean end or disarm event; the log stops when the 8 MB flash filled.

Both flights were in Angle mode.

### Jello and vibration

The unfiltered gyro noise follows motor RPM. The order spectrum peaks at 1× the motor fundamental, with smaller 2× and 3× harmonics, which is propeller and motor vibration, not a tune oscillation. The RPM filter (3 harmonics, Q 500, min 100 Hz) plus the other gyro filters knock that motor-harmonic energy down so the filtered gyro (`gyroADC`) stays under 1 deg/s at those frequencies. There is no oscillation in the PIDs. Stock simplified values are fine for now; changing PIDs will not fix the jello I see in the camera.

The flight controller does not show the O4 Lite case rattling on the frame, so a loose case with missing press nuts can still let prop vibration into the camera without showing up as a PID problem. That matches what I found after the 2026-12-01 flights, when the yellow press nuts came out of the Axisflying O4 Lite case.

![Gyro power spectral density for logs 2 and 4, unfiltered vs filtered, with motor harmonic lines](images/gyro_spectrum.png)

Gyro PSD while flying (throttle over 1100). Red is unfiltered (`gyroUnfilt`), blue is filtered (`gyroADC`). Green dotted lines are the median motor fundamental and its harmonics. The filters take the motor peaks down by a large margin on all three axes.

![Pitch spectrograms, motor outputs, and filtered gyro for logs 2 and 4](images/gyro_motor_overview.png)

Overview of both flights. Top: pitch unfiltered spectrogram with motor fundamentals from eRPM in cyan, which lock to the noise ridges. Second row: the same after filtering, much quieter. Third row: motor outputs. Bottom: filtered gyro. Log 4 has a hard tumble around 18 s, then a recovery, and a few later punch-outs.

![Order spectrum of unfiltered gyro for logs 2 and 4](images/order_spectrum.png)

Unfiltered gyro order spectrum, all axes. The dominant peak is at 1× the mean motor fundamental, with smaller peaks near 2× and 3×. That is RPM-locked mechanical noise.

### Motors at hover

Hover is throttle about 1100–1250 with a small setpoint, excluding the log 4 tumble window. Motor numbering is the Betaflight QuadX default: 0 rear right, 1 front right, 2 rear left, 3 front left.

| Motor | Position | Log 2 mean | Log 4 mean |
| --- | --- | ---: | ---: |
| 0 | Rear right | 512 | 521 |
| 1 | Front right | 454 | 443 |
| 2 | Rear left | 502 | 503 |
| 3 | Front left | 432 | 447 |
| Rear (0+2) vs front (1+3) |  | 507 vs 443, rear about 15% harder | 512 vs 445, rear about 15% harder |

The same rear-heavy split showed up in both flights, so I want to move the battery forward a bit and also check the rear props and motors.

### Current and voltage

The SpeedyBee F405 AIO is rated 40 A continuous / 45 A burst (10 s).

| Flight | Start voltage | Peak current | Lowest pack voltage while flying | V/cell at that point |
| --- | ---: | ---: | ---: | ---: |
| Log 2 | 22.87 V (3.81 V/cell, used pack) | 47.3 A | 17.36 V on a punch at about 43 A | 2.89 V/cell |
| Log 4 | 24.6 V (4.10 V/cell, fresh pack) | 42.5 A | 18.64 V | 3.11 V/cell |

Peak current was about 42–47 A, over the 40 A continuous rating and, on log 2, a bit over the 45 A burst rating. Voltage sagged to about 3.0 V/cell on those punches (2.89 V/cell on log 2, 3.11 V/cell on log 4). Fine for short bursts, but I should keep an eye on it.

### Link, failsafes, and GPS

No failsafe activity (`failsafePhase` stayed IDLE). The link held; I disarmed with the switch on the sessions that ended cleanly. Log 4 was cut off by the full flash, not by a failsafe.

GPS position was not in the blackbox frames. `stateFlags` showed `GPS_FIX` and `GPS_FIX_HOME` from the start of each session, which matches a 3D fix and a home point, without recording coordinates.

### Debug mode

`debug_mode` was 96 (CHIRP), not GYRO_SCALED, so the gyro debug fields did not record a gyro-scaled capture. That does not change the diagnosis. For the next comparison log I'll set:

```
set debug_mode = GYRO_SCALED
save
```

### Log 4 tumble

Around 18 s in the second flight there is a hard tumble (filtered gyro on the order of 800 deg/s in that window). I recovered and kept flying. There are a few later punch-outs in the same log.

### What I'll do next

1. Replace or tighten the press nuts on the O4 Lite case, add a thin damping layer or a TPU mount, and check by hand that nothing moves.
2. Put on fresh props, check the prop nuts, and spin each motor by hand for rough bearings or loose bell screws.
3. Move the battery forward a bit to even out the front and rear motor load.
4. Erase the blackbox flash so the next dump does not fill the chip mid-flight.
5. Fly the same way again, keep the raw log on my computer, and add charts plus a new row here.

No Betaflight CLI changes are needed for the jello itself. PIDs can stay at stock.

## Template for later sessions

Copy this under a new date heading, fill it in, and add a row to the table above. Keep raw `.bbl` files off this repo. Do not paste coordinates, home position, DeviceUID, serials, or `acc_calibration` values.

```md
## YYYY-MM-DD

- Local file:
- Time (ET):
- Flights / duration:
- PIDs / filters / `debug_mode`:
- Pack voltage at start, peak current, lowest V/cell:
- Failsafes / link / disarm:
- Findings:
- Charts:
- Actions / follow-up:
```
