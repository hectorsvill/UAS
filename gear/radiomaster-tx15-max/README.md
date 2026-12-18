# RadioMaster TX15 Max

Notes for my RadioMaster TX15 Max, which I received on 2026-12-07. It has an internal ExpressLRS module, and I use ExpressLRS 2.4 GHz on my smaller quads, such as the [Matrix 1S 3-inch](../../builds/matrix-1s/README.md).

Official source: [RadioMaster TX15 Max product page](https://radiomasterrc.com/products/tx15-max-radio-controller-elrs-m2)

## Specs

From RadioMaster:

| Spec | Detail |
| --- | --- |
| Internal RF | Built-in ExpressLRS, LR1121, 2.4 GHz or 900 MHz |
| Supported protocols | ExpressLRS |
| Module bay | JR-compatible bay for external modules |
| Radio firmware | EdgeTX 3.0.0 or later |
| Processor | STM32 H7 |
| Display | 3.5-inch IPS touchscreen, 480 × 320 |
| Gimbals | AG02 CNC Hall sensor gimbals, M4 sticks |
| Battery | 7.4 V 2S LiPo, two 18650 Li-ion cells, or a 21700 pack (not included) |
| Voltage range | 6.6–8.4 V DC |
| Charging / connection | USB-C |
| Storage | Built-in flash, plus microSD up to 32 GB FAT32 (a card disables the onboard flash) |
| Size / weight | 178 × 168 × 81 mm, 672 g without battery |

## Crossfire

The internal module only speaks ExpressLRS, so it can't bind to the Crossfire receivers on my Vapor-D5 and [Rekon5 Lite 6S](../../builds/rekon-six/README.md). I have a Crossfire TX module that fits the external JR bay.

To use the external module on a model in EdgeTX:

1. Set **Internal RF** to **OFF**.
2. Set **External RF** to **CRSF**.
3. Open TBS Agent Lite from the SYS tools to bind or configure Crossfire.

If TBS Agent Lite stays on "Loading", External RF is usually off.

## Setup videos

- [Radiomaster TX15 First Time Setup Tutorial](https://www.youtube.com/watch?v=ukGvkbFiRhA)
