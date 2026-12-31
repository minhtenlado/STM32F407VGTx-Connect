# Library of the STM32F407VGTx_wifi Board

This folder contains every symbol, footprint and 3D model used by the schematic and the PCB. `sym-lib-table` and `fp-lib-table` in the project root point here with `${KIPRJMOD}`, so the project opens on another computer without installing any extra library. When you share the project, keep the `lib/` folder next to the `.kicad_pro` file.

| Folder | Contents |
| --- | --- |
| `symbols/` | 23 symbols |
| `footprints/` | 24 footprints |
| `3dmodels/` | 23 STEP models |

## Sources and Licenses

| Item | Source | License |
| --- | --- | --- |
| AP63300WU-7 symbol, footprint, STEP; TS-1187A-B-A-B symbol and footprint | SnapEDA | Terms of SnapEDA |
| `USB_C_Receptacle_HRO_TYPE-C-31-M-12.step` | [ebastler/marbastlib](https://github.com/ebastler/marbastlib), original file `CON_TYPE-C-31-M-12.step`, only renamed | [CERN-OHL-P v2](https://github.com/ebastler/marbastlib/blob/main/LICENSE) |
| `SW_TS-1187A-B-A-B.step` | [MaloufSleep/ME-ESP8266](https://github.com/MaloufSleep/ME-ESP8266), original file `TS-1187A-B-A-B.step`, only renamed | MIT, text below |
| `Crystal_SMD_ECS_CSM3X-2Pin_7.6x4.1mm.step` | Drawn from the dimensions in the ECS CSM-3X datasheet (7.6 x 4.1 x 2.3 mm) | Part of this project |
| Everything else | Standard KiCad 10 libraries | CC-BY-SA 4.0 with the [exception for electronic designs](https://www.kicad.org/libraries/license/) |

There are two differences from the standard KiCad libraries: the 12 thermal vias of the ESP32-C3-WROOM-02 footprint use 0.3 mm holes instead of 0.2 mm, and the footprint filters of the connectors have no library name in them, so they match the single library used here.

### MIT License (SW_TS-1187A-B-A-B.step)

Copyright (c) 2020 Malouf

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
