# Rekon5 Lite 6S

Status: On the bench

5-inch 6S build on an HGLRC Rekon 5 Lite frame, with iFlight XING 2005 1900KV motors, a SpeedyBee F405 AIO 40A, TBS Crossfire, a DJI O4 Lite with an O4 Pro antenna, and a NewBeeDrone M10Q GPS with compass.

| Spec | Detail |
| --- | --- |
| Status | On the bench. Stack, video, receiver, and GPS are installed. Betaflight setup recorded 2026-11-28. GPS got a 3D fix on 2026-11-29. First flights on 2026-12-01. A 2026-12-03 blackbox log points the remaining jitter at the O4 Lite case, not the tune |
| Frame | HGLRC Rekon 5 Lite frame kit, 206 mm wheelbase, 5-inch ([Amazon listing](https://www.amazon.com/dp/B0FX3TVQ7N), [official page](https://www.hglrc.com/products/hglrc-rekon-5-llite-frame)). Official specs: flight controller mounts 25.5 × 25.5 mm M2, VTX mounts 20 × 20 / 25.5 × 25.5 mm M2, motor mounts 12 × 12 mm M2, camera width 19 / 20 mm, mounting height 26 mm, 5 mm carbon, frame weight 52 g. The kit includes a canopy, an integrated power board, a battery anti-slip pad, and two battery ties |
| Motors | iFlight XING 2005 1900KV unibell ×4 ([Pyrodrone listing](https://pyrodrone.com/products/iflight-xing-2005-4-6s-fpv-unibell-motor-1900kv), [official page](https://shop.iflight.com/xing-2005-4-6s-fpv-motor-unibell-pro1381)). 4–6S. Official specs: 21 g with wires, 12 × 12 mm φ2 mm mounting holes, 1.5 mm shaft (4 mm protruding), 12N14P, peak current 19.37 A. Motor mounts match the frame (12 × 12 mm). Props need a 1.5 mm shaft; iFlight lists Nazgul 5030 or any other 1.5 mm shaft prop |
| FC/ESC | SpeedyBee F405 AIO 40A ([official page](https://www.speedybee.com/speedybee-f405-aio-40a-bluejay-25-5x25-5-3-6s-flight-controller/)). STM32F405, ICM-42688P gyro, DPS310 baro, 3–6S, 40A continuous / 45A burst (10 s), current sensor scale 254 / offset 0, firmware target `SPEEDYBEEF405AIO`. The magnetometer is the GPS compass (QMC5883L), not onboard. Mounting is 25.5 × 25.5 mm with 2 mm holes, which matches the Rekon 5 Lite stack holes. The same official page lists the board size two ways (33.0 × 33.0 × 8 mm in the specs table, 36.5 × 36.5 × 7.0 mm in the fit note). Four full UARTs (UART3, UART4, UART5, UART6, plus SBUS on R2). Regulated outputs are 5V (three pads, 2A total) and 4V5 (1A, shared with 5V). There is no onboard 9V. 8 MB blackbox flash. The official page lists this board as discontinued; I already have it |
| VTX | DJI O4 Lite, installed, with a spare DJI O4 Pro antenna. Powered from an AIO 5V pad, not from a BEC and not from BAT/VBAT. O4 Lite input is 3.7–13.2 V, so it must not run from 6S. MSP DisplayPort on UART3 (T3/R3) |
| Camera mount | Axisflying O4 Lite air unit case for the DJI O4 Lite ([official page](https://axisflying.net/products/dji-04-lite-air-unit-kit)). After the 2026-12-01 flights, the yellow press nuts had come out of the case. The 2026-12-03 blackbox log agrees: the jello is mechanical, not a PID issue, so I need to reseat or replace the nuts before the next flight |
| RX | TBS Crossfire Nano RX ([official page](https://www.team-blacksheep.com/products/prod:crossfire_nano_rx)) via CRSF on UART6 (T6/R6), controlled from a TBS Tango 2. Official specs: 11 × 18 × 11 mm, 0.5 g, 3.3–8.4 V input, CRSF / SBUS / PPM / PWM. Bound, and the receiver tab showed it active |
| GPS | NewBeeDrone M10Q Micro GPS Module with Compass, model 06AG07 ([official page](https://newbeedrone.com/products/newbeedrone-m10q-micro-gps-module-with-compass)). UART5 (T5/R5) at 5V, JST 0.8 6-pin, TX/RX crossed, SCL/SDA for the compass. Official spec image: ceramic 2 dBi; GPS L1, GLONASS L1, BDS B1, Galileo E1, SBAS L1, QZSS L1; QMC5883; factory baud 115200; 1–10 Hz, default 10 Hz; protocol UBLOX + NMEA + PVT. Official materials disagree on size and weight (text: 17 × 12 × 5 mm, 2.16 g; a product image says 15 × 17 mm and ~2.6 g), so I'll weigh it. Betaflight `status` reports GPS M10 on UART5 at 57600, configured, and MAG QMC5883L. NewBeeDrone does not publish a firmware update for this module |
| Battery | 6S, capacity TBD, XT30. The frame kit includes a battery anti-slip pad and two battery ties |
| Props | iFlight Nazgul 5030 tri-blade ([official page](https://shop.iflight.com/nazgul-5030-tri-blade-prop-cw-ccw-3sets-pro1382)). Official specs: 5-inch, 3-blade, 3.0 pitch, 1.5 mm center hole, made for XING 2005 / XING2 1806 motors |
| AUW | TBD. I'll weigh it after the build |
| Operating mode | Recreational by default. I only fly this aircraft under Part 107 for a project. |
| Remote ID | I'll fly this recreationally. If the all-up weight with the battery is under 250 g, no registration or Remote ID is needed. At 250 g or more, it needs FAA registration and Remote ID (a broadcast module). For Part 107 work, I'll register it and add a Remote ID module. [FAA Remote ID](https://www.faa.gov/uas/getting_started/remote_id) |
| Betaflight config | See Betaflight & ESC setup and Full CLI config below (2026-11-28 `diff all`, plus GPS tab settings from 2026-11-29). Link `configs/betaflight/rekon-six/` here once I add a file copy |
| Blackbox logs | [blackbox/](blackbox/README.md). Charts and write-ups live there. Raw `.bbl` files stay on my computer, because the header includes a DeviceUID |
| Brain note | The full parts list with prices lives in my private notes |

## Firmware

Betaflight 2026.6.2, target `SPEEDYBEEF405AIO`. From the 2026-11-28 CLI: `Betaflight / STM32F405 2026.6.2 Sep 17 2026 / 15:08:41 (e0b7bb01b) MSP API 1.48`, config rev `3a406c5`. Craft name `Rekon5`. CHIRP is available in this build. The stock firmware was 4.5.1.

## Wiring

### DJI O4 Lite to SpeedyBee F405 AIO, no BEC

| O4 wire | Signal | AIO pad |
| --- | --- | --- |
| Red | VCC (3.7–13.2 V) | 5V |
| Black | Power GND | GND |
| White | O4 RX | T3 |
| Grey | O4 TX | R3 |
| Brown | Signal GND | Signal GND |
| Yellow | S.Bus | Not connected |

### GPS and receiver

| Module | AIO pads |
| --- | --- |
| NewBeeDrone M10Q | 5V, GND, GPS TX to R5, GPS RX to T5, SCL/SDA to the compass pads |
| TBS Crossfire Nano RX | T6/R6, board default Serial Rx UART |

The GPS ceramic patch faces the sky, clear of carbon, the O4 antenna, and the frame. Front-to-back rotation of the patch does not matter for GPS lock. Compass alignment is still to do.

## Betaflight & ESC setup

Recorded 2026-11-28 from `diff all`, with GPS tab notes from 2026-11-29.

### Firmware

- Betaflight 2026.6.2, target `SPEEDYBEEF405AIO`
- Craft name `Rekon5`

### Board alignment

- `align_board_yaw = 0`. The target default is 45, so this dump overrides it
- `small_angle = 180` so it can arm upside down for turtle
- Accelerometer calibrated on the board. I don't publish `acc_calibration`

### Ports

| Port | Setting |
| --- | --- |
| USB VCP | MSP on |
| UART1 | MSP (board default, SpeedyBee Bluetooth). Not in the dump |
| UART2 | Off |
| UART3 | MSP + VTX MSP DisplayPort (`serial UART3 131073`) for the O4 Lite on T3/R3 |
| UART4 | Off |
| UART5 | GPS (`serial UART5 2`) on T5/R5. Auto Config set the M10Q to 57600 |
| UART6 | Serial Rx, Crossfire on T6/R6. Board default `SERIALRX_UART`. Not in the dump. Protocol is CRSF, which is the 2026.6.2 default when CRSF is in the build |

### Modes

From the 2026-11-28 `diff all`. Mode names are the Betaflight 2026.6.2 permanent IDs for those `aux` lines.

| Mode | AUX | Range |
| --- | --- | --- |
| ARM | AUX1 | 1700–2100 |
| ALT HOLD | AUX3 | 1300–1700 |
| TELEMETRY | AUX3 | 1925–2100 |
| BLACKBOX | AUX4 | 1400–1600 |
| BLACKBOX ERASE | AUX4 | 1800–2100 |
| FLIP OVER AFTER CRASH | AUX2 | 1700–2100 |

CHIRP is not on a switch in this dump. `debug_mode = CHIRP` is set. Before the Autotune / chirp flight, assign CHIRP to a switch that stays put.

GPS Rescue is not on a switch. Failsafe is still the default drop.

### VTX

- DJI O4 Lite, O4 Pro antenna
- Control: MSP DisplayPort on UART3
- Power: AIO 5V pad. Do not use BAT/VBAT or a 6S BEC output that exceeds 13.2 V
- OSD: MSP 53 × 20. Units imperial. Alarms: LQ 70, RSSI −100 dBm, capacity 1100 mAh, altitude 120 m, distance 400 m
- GPS lat/lon, sats, home arrow, and home distance are on the OSD. They will be in DVR, so blur or crop coordinates before posting

### GPS

- Protocol UBLOX, Auto Config ON. Leave both. Auto Config moved the module from its factory 115200 to 57600, and `status` shows it connected and configured. Do not force 115200
- 2026-11-29 GPS tab, not in the 2026-11-28 dump:

```
set gps_provider = UBLOX
set gps_auto_config = ON
set gps_ublox_use_galileo = ON
set gps_set_home_point_once = ON
set gps_sbas_mode = AUTO
save
```

- USB-C is enough to power the module and acquire sats
- 2026-11-29: first 3D fix on USB used 4 sats in the solution, PDOP 5.88. Later it showed 5 sats. That is enough to know the M10Q works. It is not enough to trust GPS Rescue
- Next field session: wait for 8+ sats, a 3D fix, and home locked before arming. Then set GPS Rescue and test it. Keep the ceramic facing the sky
- I do not put GPS coordinates, maps, or the flight-controller ID in this repo

### CPU and filters

- `pid_process_denom = 2` (4 kHz PID)
- `motor_pwm_protocol = DSHOT300`, `dshot_bidir = ON`
- `dyn_notch_count = 1`, `dyn_notch_q = 500`
- 2026-11-29 `status` on USB, radio off: CPU 40%, gyro about 8 kHz, OSD MSP 53 × 20, 8 MB flash. Not a flight load

### Rates

Still the defaults in the 2026-11-28 dump. Starting Actual rates I planned, not confirmed in a dump:

```
rateprofile 0
set rates_type = ACTUAL
set roll_rc_rate = 20
set pitch_rc_rate = 20
set yaw_rc_rate = 20
set roll_srate = 75
set pitch_srate = 75
set yaw_srate = 65
set roll_expo = 40
set pitch_expo = 40
set yaw_expo = 30
set throttle_limit_type = OFF
save
```

Center 200 deg/s. Max 750 deg/s roll and pitch, 650 yaw.

### PIDs for the chirp

Profile 0 in the dump has feedforward 0, `d_max_roll = 30`, `d_max_pitch = 34`, and simplified D max and feedforward gains at 0. That is what the chirp expects. Turn feedforward back on after Autotune.

### Blackbox

- Device is the onboard 8 MB flash (board default)
- `debug_mode = CHIRP`, sample rate 1/2, high resolution on
- Mag, alt, RSSI, acc, motors, and GPS logging are still disabled in the dump. For the chirp I still need:

```
set blackbox_disable_motors = OFF
save
```

That line is not confirmed in a later dump.

### ESC

- Motors tab on 2026-11-28 showed Bluejay 0.19, layout J-H-40, 48 kHz
- I set up a flash to Bluejay 0.21.0, same layout J-H-40, 48 kHz, both top checkboxes unchecked. I have not confirmed that all four ESCs show 0.21.0 and that direction is still Normal
- `motor_poles` is not in the dump. Betaflight's default is 14, which matches the XING 2005 12N14P. Confirm with `get motor_poles` before trusting RPM in a log
- Bidirectional DShot is on. Protocol is DShot300

### Still to do

- Reseat or replace the yellow press nuts in the Axisflying O4 Lite case, then check whether the jitter is gone
- Confirm Bluejay 0.21.0 on all four ESCs, directions still Normal, then spin each motor with props off
- `set blackbox_disable_motors = OFF` if I have not already
- Paste or confirm the Actual rates above, then `diff rates`
- Assign CHIRP to a switch that stays put before Autotune
- Calibrate the compass outdoors
- At the next field session, wait for 8+ sats and a 3D fix with home locked, then set and test GPS Rescue. Failsafe is still the default drop
- Maiden, then a chirp flight if it flies clean and the motors come down cool. Turn feedforward back on after Autotune
- Confirm current scale in a log (board default 254 / offset 0)
- Choose 6S XT30 packs and a low-ESR capacitor if not already on the leads
- Weigh the aircraft, then decide on Remote ID
- Props on, Nazgul 5030, check rotation before the maiden

## Next steps

Remaining setup is listed under Still to do. Status stays On the bench until the jitter is fixed.

## Photos

I'll add photos in the `images/` folder next to this README and link them with relative paths. Each image stays under ~1 MB, with location EXIF removed. I don't add GPS map or coordinate OSD screenshots.

Planned filenames:

- `images/rekon-six-front.jpg` and `images/rekon-six-right.jpg` at the top of this page
- `images/rekon-six-back.jpg` and `images/rekon-six-left.jpg` in this section

## Parts list (copy/paste)

Caption I can paste to Instagram or X:

```text
Rekon5 Lite 6S
Frame: HGLRC Rekon 5 Lite (206 mm)
FC/ESC: SpeedyBee F405 AIO 40A
Motors: iFlight XING 2005 1900KV
RX: TBS Crossfire Nano RX
Radio: TBS Tango 2
VTX: DJI O4 Lite, O4 Pro antenna
GPS: NewBeeDrone M10Q with compass
Firmware: Betaflight 2026.6.2
Battery: 6S XT30
Props: iFlight Nazgul 5030 tri-blade
#fpv #fpvdrone #betaflight #crossfire
```

## Build log

- 2026-11-21: Build started. I chose the name Rekon Six. Parts on hand or chosen: Rekon 5 Lite frame, XING 2005 1900KV motors, SpeedyBee F405 AIO 40A, and a TBS Crossfire Nano RX. I'm planning a DJI O4 Lite for video.
- 2026-11-21: I chose a spare DJI O4 Pro antenna I already have, and iFlight Nazgul 5030 tri-blade props. I'll weigh the aircraft after the build before deciding on Remote ID.
- 2026-11-21: Packs and the pigtail will be XT30, plus a low-ESR capacitor.
- 2026-11-21: I'm adding a NewBeeDrone M10Q Micro GPS Module with Compass for GPS Rescue and OSD position. I'll wire it to a spare SpeedyBee UART at 5V and mount it on top, away from the O4 Lite VTX and antenna.
- 2026-11-25: O4 Lite wiring is the AIO 5V pad and T3/R3, no BEC. O4 Lite must not run from 6S.
- 2026-11-27: Stock firmware was Betaflight 4.5.1 with factory defaults.
- 2026-11-28: On Betaflight 2026.6.2. Ports: UART3 MSP DisplayPort for the O4 Lite, UART5 GPS, UART6 Crossfire. Receiver bound and modes set. DShot300, bidirectional DShot, PID loop 4 kHz. Blackbox set up for a chirp. Feedforward 0 for that test. ESCs showed Bluejay 0.19. I set up a flash to Bluejay 0.21.0, layout J-H-40, 48 kHz; not confirmed finished. GPS Rescue not set. Failsafe still the default drop.
- 2026-11-29: GPS `status` shows M10 on UART5 at 57600, configured, mag QMC5883L. GPS tab: Use Galileo on, Set Home Point Once on, Ground Assistance Auto-detect. First 3D fix on USB, later 5 sats. GPS Rescue waits for the next field flight, with 8+ sats and a solid 3D fix.
- 2026-12-01: Renamed the build from Rekon Six to Rekon5 Lite 6S. First flights today, with a couple of setbacks. I'm seeing jitter in flight and still working it out.
- 2026-12-01: The camera is in an Axisflying O4 Lite air unit case. After flying, I found the yellow press nuts had come out of the case, which may explain the jitter.
- 2026-12-03: Two flights, about 98 seconds of blackbox. The log says the jello is mechanical, not the tune: stock PIDs, RPM-locked gyro noise that the filters bring down, rear motors about 15% harder at hover, and peak current 42–47 A. I still need to fix the O4 Lite case press nuts. Charts and write-up are in [blackbox/](blackbox/README.md). The raw `.bbl` stays on my computer because the header includes a DeviceUID.

## Links

- [Blackbox logs](blackbox/README.md)
- [HGLRC Rekon 5 Lite frame (official)](https://www.hglrc.com/products/hglrc-rekon-5-llite-frame)
- [HGLRC Rekon 5 Lite frame kit (Amazon)](https://www.amazon.com/dp/B0FX3TVQ7N)
- [iFlight XING 2005 4–6S unibell (official)](https://shop.iflight.com/xing-2005-4-6s-fpv-motor-unibell-pro1381)
- [iFlight XING 2005 1900KV (Pyrodrone)](https://pyrodrone.com/products/iflight-xing-2005-4-6s-fpv-unibell-motor-1900kv)
- [SpeedyBee F405 AIO 40A (official)](https://www.speedybee.com/speedybee-f405-aio-40a-bluejay-25-5x25-5-3-6s-flight-controller/)
- [TBS Crossfire Nano RX (official)](https://www.team-blacksheep.com/products/prod:crossfire_nano_rx)
- [iFlight Nazgul 5030 tri-blade prop (official)](https://shop.iflight.com/nazgul-5030-tri-blade-prop-cw-ccw-3sets-pro1382)
- [NewBeeDrone M10Q Micro GPS Module with Compass (official)](https://newbeedrone.com/products/newbeedrone-m10q-micro-gps-module-with-compass)
- [NewBeeDrone M10Q spec image](https://cdn.shopify.com/s/files/1/1126/9610/files/GPS-EN_04_1.png)
- [NewBeeDrone M10Q wiring image](https://cdn.shopify.com/s/files/1/1126/9610/files/GPS-EN_05.jpg)
- [Betaflight GPS wiki](https://www.betaflight.com/docs/wiki/guides/current/Gps)
- [Betaflight GPS tab](https://www.betaflight.com/docs/wiki/app/gps-tab)
- [FAA Remote ID](https://www.faa.gov/uas/getting_started/remote_id)
- [FAA Remote ID Declaration of Compliance list](https://uasdoc.faa.gov/)

## PIDs & rates

PIDs are Betaflight defaults except profile 0 feedforward 0 and D max equal to D, for the chirp. Rates were still the defaults in the 2026-11-28 dump. See the planned Actual rates under Rates above.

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
get motor_poles
```

`diff profile` and `diff rates` show only changed values.

Current PID/rates diff, from the 2026-11-28 `diff all`:

```
profile 0
set f_pitch = 0
set f_roll = 0
set f_yaw = 0
set d_max_roll = 30
set d_max_pitch = 34
set simplified_d_max_gain = 0
set simplified_feedforward_gain = 0
# rates were still defaults in this dump
```

## Full CLI config

Reproduce this config from a fresh Betaflight flash of the same target (after defaults). `defaults` is not needed after a full chip erase. `acc_calibration` is board-specific, so recalibrate the accelerometer instead of pasting it. I left `mcu_id`, `signature`, and `acc_calibration` out.

2026-11-28 `diff all`:

```
batch start
defaults nosave
board_name SPEEDYBEEF405AIO
manufacturer_id SPBE
# name: Rekon5
feature GPS
feature TELEMETRY
feature LED_STRIP
feature OSD
serial UART3 131073 115200 57600 0 115200
serial UART5 2 115200 57600 0 115200
aux 0 0 0 1700 2100 0 0
aux 1 3 2 1300 1700 0 0
aux 2 20 2 1925 2100 0 0
aux 3 26 3 1400 1600 0 0
aux 4 31 3 1800 2100 0 0
aux 5 35 1 1700 2100 0 0
set dyn_notch_count = 1
set dyn_notch_q = 500
set blackbox_sample_rate = 1/2
set blackbox_disable_mag = ON
set blackbox_disable_alt = ON
set blackbox_disable_rssi = ON
set blackbox_disable_acc = ON
set blackbox_disable_motors = ON
set blackbox_disable_gps = ON
set blackbox_high_resolution = ON
set dshot_bidir = ON
set motor_pwm_protocol = DSHOT300
set align_board_yaw = 0
set small_angle = 180
set pid_process_denom = 2
set osd_units = IMPERIAL
set osd_link_quality_alarm = 70
set osd_rssi_dbm_alarm = -100
set osd_cap_alarm = 1100
set osd_alt_alarm = 120
set osd_distance_alarm = 400
set osd_rssi_pos = 608
set osd_link_quality_pos = 2641
set osd_rssi_dbm_pos = 2656
set osd_tim_1_pos = 448
set osd_tim_2_pos = 2560
set osd_current_pos = 608
set osd_mah_drawn_pos = 2624
set osd_gps_speed_pos = 2587
set osd_gps_lon_pos = 3560
set osd_gps_lat_pos = 3528
set osd_gps_sats_pos = 2644
set osd_home_dir_pos = 2649
set osd_home_dist_pos = 3693
set osd_altitude_pos = 2577
set osd_avg_cell_voltage_pos = 2592
set debug_mode = CHIRP
set craft_name = Rekon5
profile 0
set f_pitch = 0
set f_roll = 0
set f_yaw = 0
set d_max_roll = 30
set d_max_pitch = 34
set simplified_d_max_gain = 0
set simplified_feedforward_gain = 0
rateprofile 0
save
```

GPS tab settings from 2026-11-29. These are not in the dump above. `gps_provider` and `gps_auto_config` are also the 2026.6.2 defaults.

```
set gps_provider = UBLOX
set gps_auto_config = ON
set gps_ublox_use_galileo = ON
set gps_set_home_point_once = ON
set gps_sbas_mode = AUTO
save
```
