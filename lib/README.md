# Thư viện của bo mạch STM32F407VGTx_wifi

Đây là toàn bộ symbol, footprint và mô hình 3D mà schematic và PCB đang dùng. `sym-lib-table` và `fp-lib-table` ở thư mục gốc trỏ vào đây bằng `${KIPRJMOD}`, nên mở project trên máy khác không cần cài thêm thư viện. Khi gửi project, giữ thư mục `lib/` nằm cạnh file `.kicad_pro`.

| Thư mục | Nội dung |
| --- | --- |
| `symbols/` | 23 symbol |
| `footprints/` | 24 footprint |
| `3dmodels/` | 23 mô hình STEP |

## Nguồn và giấy phép

| Thành phần | Nguồn | Giấy phép |
| --- | --- | --- |
| Symbol, footprint, STEP của AP63300WU-7; symbol và footprint của TS-1187A-B-A-B | SnapEDA | Theo điều khoản của SnapEDA |
| `USB_C_Receptacle_HRO_TYPE-C-31-M-12.step` | [ebastler/marbastlib](https://github.com/ebastler/marbastlib), file gốc `CON_TYPE-C-31-M-12.step`, chỉ đổi tên | [CERN-OHL-P v2](https://github.com/ebastler/marbastlib/blob/main/LICENSE) |
| `SW_TS-1187A-B-A-B.step` | [MaloufSleep/ME-ESP8266](https://github.com/MaloufSleep/ME-ESP8266), file gốc `TS-1187A-B-A-B.step`, chỉ đổi tên | MIT, nội dung bên dưới |
| `Crystal_SMD_ECS_CSM3X-2Pin_7.6x4.1mm.step` | Vẽ lại theo kích thước trong datasheet ECS CSM-3X (7,6 x 4,1 x 2,3 mm) | Thuộc project này |
| Phần còn lại | Thư viện chuẩn KiCad 10 | CC-BY-SA 4.0 kèm [ngoại lệ cho thiết kế điện tử](https://www.kicad.org/libraries/license/) |

Hai chỗ khác thư viện chuẩn KiCad: 12 via tản nhiệt của footprint ESP32-C3-WROOM-02 dùng lỗ 0,3 mm thay vì 0,2 mm, và footprint filter của các connector bỏ phần tên thư viện để khớp với tên thư viện chung ở đây.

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
