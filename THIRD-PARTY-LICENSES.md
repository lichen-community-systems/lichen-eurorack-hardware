# Third-Party Parts in the Lichen KiCad Library

The Lichen symbol and footprint libraries, `Lichen.kicad_sym` and `Lichen.pretty`, include parts by other people. This file credits their authors and includes their licenses. The license for the rest of the library is in the [README](README.md#symbols-and-footprints-library).

## Winterbloom

These parts are from the [Winterbloom KiCad library](https://github.com/wntrblm/winterbloom_kicad_library) by [Winterbloom](https://winterbloom.com).

| Part | Changes |
|:---|:---|
| Footprint `MountingHole_M3_Slotted_Eurorack` | Converted to the KiCad 9 format, with a new description |
| Footprint `Miniature_Switch_SPDT_2.54MM` | Converted to the KiCad 9 format, with a new description |
| Footprint `AudioJack_WQP518MA_No_S` | Converted to the KiCad 9 format, with a new description and a different 3D model |
| Symbols `LM4040-10`, `MCP4728`, `MCP6002`, and `MCP6004` | Different part numbers and supplier fields |
| Symbols `Eurorack_Power_2x5P_Shrouded_TH`, `Eurorack_Power_SMD`, and `Eurorack_Power_TH` | Renamed from `Eurorack_Power`, with different footprints and supplier fields |

Winterbloom's license:

> These symbols and footprints are largely derived from KiCAD library symbols,
> and are made available under the same license:
> https://kicad.org/libraries/license/
>
> licensed under the Creative Commons CC-BY-SA 4.0 License
> (https://creativecommons.org/licenses/by-sa/4.0/legalcode), with the following
> exception:
>
> To the extent that the creation of electronic designs that use
> 'Licensed Material' can be considered to be 'Adapted Material', then the
> copyright holder waives article 3 of the license with respect to these designs
> and any generated files which use data provided as part of the
> 'Licensed Material'.

## Electrosmith and Daisy

### Seed3-DevKit-Eurorack

These footprints are also in the [Seed3-DevKit-Eurorack](https://github.com/daisyaudio/Seed3-DevKit-Eurorack) hardware design files, which are licensed under the CERN Open Hardware Licence Version 2 - Permissive (SPDX-License-Identifier: CERN-OHL-P-2.0). The full text is in [LICENSES/CERN-OHL-P-2.0.txt](LICENSES/CERN-OHL-P-2.0.txt).

| Part | Name in Seed3-DevKit-Eurorack | Changes |
|:---|:---|:---|
| Footprint `TL1105SPF250Q_SILK` | `TL1105SPF250Q_SILK` | Converted to the KiCad 9 format on 2026-12-24, with a new description |
| Footprint `Potentiometer_Alpha_RD901_Eurorack` | `9MM_SNAP-IN_POT_SILK` | Renamed on 2025-12-14, with some outlines removed and a 3D model added |
| Footprints `Eurorack_Power_Shrouded_TH_Staggered` and `Eurorack_Power_Shrouded_TH_Staggered_Small` | `EURO_PWR_HEADER_LOCK` | Only the hole pattern is the same. Each pair of holes is offset by 0.127 mm from the center line, in alternating directions, which keeps the header in place during soldering. The pads are numbered from 1 to 10, -12 V and +12 V are at the opposite ends, and the drawing is Lichen's own |

DAISY is a registered trademark of Qu-Bit Electronix, Inc.

### DaisyKiCad

These parts are from Electrosmith's DaisyKiCad library, which is available from the [Patch SM documentation](https://docs.daisy.audio/hardware/PatchSM/). It is shared under the [MIT License](#mit-license).

| Part | Name in DaisyKiCad | Changes |
|:---|:---|:---|
| Symbol `Daisy_Patch_Submodule` | `Daisy_Patch_SM` | Pin A7 is passive |
| Footprint `Daisy_Patch_Submodule` | `DAISY_PATCH_SM` | Turned over for the back of the board. The holes are staggered by 0.127 mm, and all the pads are round and the same size |
| Footprint `Daisy_Patch_Submodule_SMD` | `DAISY_PATCH_SM` | Only the board outline and pin names are the same. The sockets are KiCad's `PinSocket_2x05_P2.54mm_Vertical_SMD` |

## Raspberry Pi

These footprints match footprints in two of Raspberry Pi's KiCad designs, which are shared under the [MIT License](#mit-license).

| Part | Design and footprint | Changes |
|:---|:---|:---|
| `L_pol_2016` | [RP2350A minimal board](https://datasheets.raspberrypi.com/rp2350/Minimal-KiCAD.zip), `abracon_aota-b201610s3r3-101-t` | Renamed. The drawing is Lichen's own |
| `RPi_PicoW_SMD_TH` | [VGA, SD card, and audio demo board](https://datasheets.raspberrypi.com/rp2040/VGA-KiCAD.zip), `rpi_pico2_smd_th` | The debug pads are in the Pico W's positions, and the antenna and debug pads have keep-out markings |
| `RPi_Pico_SMD_TH_With_LiPo_SHIM` and `Pimoroni LiPo SHIM for Pico` | The same board, `rpi_pico2_smd_th` | Changed to fit Pimoroni's LiPo SHIM |

The footprint `C_0402_1005Metric_small_pads` is KiCad's `C_0402_1005Metric` with smaller pads. Raspberry Pi made that change for an earlier version of its RP2350A design. KiCad's license applies to it.

## TPCWare

The symbol `PicoW` is the `Pico` symbol from [KiCad-RP-Pico](https://github.com/ncarandini/KiCad-RP-Pico) by TPCWare, with a different name. It is licensed under the [Creative Commons CC-BY-SA 4.0 License](https://creativecommons.org/licenses/by-sa/4.0/legalcode), with the same exception as KiCad's libraries.

## 4ms

These parts are from the [4ms KiCad library](https://github.com/4ms/4ms-kicad-lib), which is in the public domain under the [Unlicense](https://unlicense.org). It doesn't require credit.

- Symbols `LD1117-3.3V-SOT223`, `LD1117-5.0V-SOT223`, and `LM4040-2.5`
- Footprints `C_0603`, `C_0805`, `C_1210`, and `R_0603`

## MIT License

This license applies to the parts from DaisyKiCad and Raspberry Pi.

> MIT License
>
> Copyright (c) 2025 Electrosmith
>
> Copyright (c) 2026 Raspberry Pi Ltd
>
> Permission is hereby granted, free of charge, to any person obtaining a copy
> of this software and associated documentation files (the "Software"), to deal
> in the Software without restriction, including without limitation the rights
> to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
> copies of the Software, and to permit persons to whom the Software is
> furnished to do so, subject to the following conditions:
>
> The above copyright notice and this permission notice shall be included in all
> copies or substantial portions of the Software.
>
> THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
> IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
> FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
> AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
> LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
> OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
> SOFTWARE.
