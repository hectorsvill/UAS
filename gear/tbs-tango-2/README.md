# TBS Tango 2

Notes for my TBS Tango 2. I use it for my Crossfire quads, including the [Rekon5 Lite 6S](../../builds/rekon-six/README.md), which has a TBS Crossfire Nano RX.

Official sources:

- [TBS Tango 2 Manual (rev. 2022-04-20)](https://www.team-blacksheep.com/tbs-tango2-manual.pdf)
- [TBS Crossfire Nano RX](https://www.team-blacksheep.com/products/prod:crossfire_nano_rx)

## Specs

From the TBS manual:

| Spec | Detail |
| --- | --- |
| Type | All-in-one radio |
| RC system | Built-in TBS Crossfire MicroTX |
| Frequency bands | 915 MHz (USA, Asia, Australia), 868 MHz (EU, Russia) |
| Output power | 25 mW to 1 W |
| Firmware | TBS FreedomTX, an OpenTX fork |
| Channels | 8 or 12 (Crossfire) |
| Display | 1.2-inch OLED, 128 × 96 |
| Gimbals | Full-size Hall sensor gimbals |
| Battery | Internal 3.7 V 5000 mAh LiPo, charged over USB-C |
| Runtime | About 8 hours |
| Size / weight | 157 × 130 × 70 mm, 345 g |

The built-in module is Crossfire only. It doesn't bind to ExpressLRS receivers.

## External module

I added a Darwin Vantac ELRS 2.4 GHz Lite TX module to my Tango 2 so it can also fly my ExpressLRS quads.

## Battery

The manual lists the battery levels:

| Voltage | Level |
| --- | --- |
| 3.81 V and over | Level 4, fully charged |
| 3.71 V | Level 3 |
| 3.61 V | Level 2 |
| 3.41 V | Level 1, beep and flashing battery icon |
| 3.38 V | Critical, beep and flashing battery icon |
