# BluAX build of HexOS

This branch (`bluax`) is HexOS with support added for the **Digital Shovel BluAxe**: a single BM1370 Bitaxe-style board powered over **15 V USB-C PD**. The board ships with board version **602** (Gamma), and our earlier BluAX build of AxeOS stores board version **320**.

**Community build. Tested on one BluAxe only.** Use it only on the BluAxe. It is not for other Bitaxe models.

## What changed vs HexOS

- **BluAx family and board 320.** New `BLUAX` family and a `320` board entry in `main/device_config.h`: one BM1370, EMC2101, TPS546, nominal input 15 V.
- **Power regulator (TPS546) for the BluAx.** In `main/power/vcore.c` the BluAx gets Digital Shovel's BluAX values: input overvoltage fault limit **16.5 V** (the Gamma limit is 6.5 V, which shuts the ASIC off at 15 V), Vout range 0.95-2 V, overcurrent limits 55 A warn / 75 A fault.
- **Board 602 / 60x handled as 320.** In `main/device_config.c`, a stored board version of 602, any other `60x`, or an unset value is treated as `320` in memory at boot. Nothing is written to NVS.
- **GitHub release check disabled.** The HexOS Update page no longer lists HexOS releases, so a stock HexOS image (Gamma 6.5 V limit) is not offered. Manual file upload still works.
- The BM1370 init and the rest of HexOS are unchanged.

## Credits and license

- [HexOS](https://github.com/heliospool/HexOS), built and maintained for HeliosPool by Z3r0XG.
- [bitaxeorg/ESP-Miner](https://github.com/bitaxeorg/ESP-Miner) (upstream AxeOS).
- BluAX board and regulator values come from Digital Shovel's BluAX firmware.
- License: GPL-3.0, same as HexOS and ESP-Miner. The LICENSE file is unchanged. Corresponding source: this repository, branch `bluax`, at the release tag.

Install and rollback notes are in the release.
