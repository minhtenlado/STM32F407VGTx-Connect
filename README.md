# STM32F407VGTx Connect — Wi-Fi & Bluetooth LE Development Board

**4-Layer PCB | KiCad 10 | STM32F407 + STM32F103 + ESP32-C3**

**Custom STM32 development board** based on the **STM32F407VGTx (ARM Cortex-M4)**, designed in **KiCad 10** with an **STM32F103CBTx onboard debug-probe circuit**, **USB Type-C**, **ESP32-C3 Wi-Fi/Bluetooth LE**, a **3.3 V / 3 A buck regulator**, and GPIO expansion headers.

![MCU](https://img.shields.io/badge/MCU-STM32F407VGTx-1664a3?style=flat-square)
![KiCad](https://img.shields.io/badge/EDA-KiCad%2010-3156a3?style=flat-square)
![PCB](https://img.shields.io/badge/PCB-4%20Copper%20Layers-147d64?style=flat-square)
![Wireless](https://img.shields.io/badge/Wireless-Wi--Fi%20%2B%20BLE-087c95?style=flat-square)
![Debug](https://img.shields.io/badge/Debug-CMSIS--DAP%20Planned-6264a3?style=flat-square)
![Status](https://img.shields.io/badge/Hardware-Prototype%20Pending-e7a12f?style=flat-square)

> [!IMPORTANT]
> **Project status:** the repository contains the **schematic, 4-layer PCB, 3D images, Gerber/drill files, BOM, placement data, the component library in `lib/` and the reference source code of the debug firmware**. ERC and DRC in KiCad 10.0.6 report 0 errors. The board **has not been assembled or tested yet**. The files in `production/` are still from the old layout, so do not order boards from them.
>
> **`firrmware_STLINKV2/` contains the source code of [dap42](https://github.com/devanlai/dap42) (open-source CMSIS-DAP). It is NOT the official ST-LINK/V2 firmware.** Its pins match the schematic, but it has not been run on this board yet.

## 1. PCB 3D Preview

### Board Overview

[![STM32F407 Connect — 3D PCB overview](Images/board_3D%281%29.png)](Images/board_3D%281%29.png)

### Two More 3D Views

| 3D View 01 | 3D View 02|
| :---: | :---: |
| [![STM32F407 Connect — 3D view from the ESP32 side](Images/board_3D%282%29.png)](Images/board_3D%282%29.png) | [![STM32F407 Connect — 3D view from the USB-C side](Images/board_3D%283%29.png)](Images/board_3D%283%29.png) |

> **Note:** All three images are 3D renders from KiCad, not photos of a fabricated or assembled board. Click an image to open the original.

## 2. PCB Layout — 4 Copper Layers

The board has **four copper layers**: `F.Cu`, `In1.Cu`, `In2.Cu`, `B.Cu`. The images below come directly from the [`Images/`](Images/) folder of the project.

| Front Copper — `F.Cu` | Inner Copper 1 — `In1.Cu` |
| :---: | :---: |
| [![PCB Front Copper](Images/F_cu.png)](Images/F_cu.png) | [![PCB Inner Layer 1](Images/in1.png)](Images/in1.png) |

| Inner Copper 2 — `In2.Cu` | Back Copper — `B.Cu` |
| :---: | :---: |
| [![PCB Inner Layer 2](Images/in2.png)](Images/in2.png) | [![PCB Back Copper](Images/B_cu.png)](Images/B_cu.png) |

### All Copper Layers

[![All PCB copper layers](Images/ALL_layers.png)](Images/ALL_layers.png)

### Footprint Placement

[![PCB footprint placement](Images/footprint.png)](Images/footprint.png)

> [!NOTE]
> The layer images and the production files are **design outputs**. They do not prove that the signal traces have passed SI/EMC checks or hardware tests.

## 3. System Architecture

```mermaid
flowchart TB
    HOST["PC / Laptop"] -->|"USB Type-C / J2"| USB["USB D+ / D- + Type-C CC"]
    USB --> F103["STM32F103CBTx / U1<br/>Onboard CMSIS-DAP candidate"]
    F103 -->|"SWDIO / SWCLK / NRST"| F407["STM32F407VGTx / U3<br/>Main MCU — Cortex-M4"]
    F103 <-->|"USART / Virtual COM planned"| F407
    F407 <-->|"UART2"| ESP["ESP32-C3-WROOM-02 / U4<br/>2.4 GHz Wi-Fi + Bluetooth LE"]
    F407 --- GPIO["GPIO expansion headers"]
    USB -->|"VBUS / D3"| PWR["AP63300WU-7 / U5<br/>3.3 V Buck regulator"]
    PWR --> F103
    PWR --> F407
    PWR --> ESP
    PROG["External SWD programmer"] -->|"J1 / program the STM32F103"| F103
    EXT["External UART programmer"] -->|"J13 / ESP32 UART0"| ESP
```

This is the **intended hardware architecture**. CMSIS-DAP, the Virtual COM port and Wi-Fi/BLE work only after the right firmware has been installed and tested on a real board.

## 4. Hardware Overview

| Block | Component / connector | Role |
| --- | --- | --- |
| Main MCU | **U3 — STM32F407VGTx** | ARM Cortex-M4 MCU, runs the main application |
| Debug MCU | **U1 — STM32F103CBTx** | Onboard debug-probe hardware, intended for CMSIS-DAP |
| Wireless | **U4 — ESP32-C3-WROOM-02** | 2.4 GHz Wi-Fi, Bluetooth Low Energy (BLE) |
| USB | **J2 — USB-C 2.0 (16-pin)** | USB data and power input |
| USB ESD | **U2 — USBLC6-2SC6** | ESD protection for USB D+/D− |
| Power converter | **U5 — AP63300WU-7**, **L1 — 4.7 µH** | 5 V to 3.3 V buck, IC rated for up to 3 A output |
| Reverse-current blocking | **D3 — SS34** | Schottky diode in the USB supply path |
| Clocks | **Y1, Y2 — 8 MHz** | Separate HSE crystals for the STM32F103 and the STM32F407 |
| GPIO expansion | **J3, J4, J5, J11, J12** | Expansion headers with the GPIO pins of the project |
| Debug-MCU programming | **J1 — 1×5 header** | Programs or recovers the STM32F103 with an external SWD probe |
| ESP32 programming | **J13 — 1×5 header** | UART0 header of the ESP32-C3 |
| UART jumpers | **JP1, JP2** | Connect or disconnect the UART between the STM32F407 and the ESP32 |
| User controls | **S1, S2, S3, SW2** | Push buttons and a switch, see the schematic |
| Project library | **`lib/`** | All symbols, footprints and 3D models of the board |

### System Power

USB power goes through **D3 (SS34)**, then the **AP63300WU-7** generates the **3.3 V** rail for the circuits on the board. The buck design has **L1 = 4.7 µH**, a bootstrap capacitor, a voltage divider on FB, and input and output filter capacitors.

> [!WARNING]
> **3 A is the output rating of the buck IC, not the current that every USB-C port on a computer can supply.** The available current depends on the USB source, the CC resistors, the cable, the overcurrent protection and the actual load. Check the peak current of the ESP32-C3, the component temperatures and the supply capability before you use the full load.
>
> The USBLC6-2SC6 protects against **ESD pulses**. It does **not replace** a device that limits continuous overcurrent on VBUS.

### HSE and RTC

- **Y1 = 8 MHz:** intended HSE source of the STM32F103.
- **Y2 = 8 MHz:** HSE of the STM32F407, connected to **PH0/OSC_IN** and **PH1/OSC_OUT**.
- The load capacitors are shown in the schematic. Check their final values against the datasheet of the actual crystal and the parasitics of the layout.
- The design does not use an external 32.768 kHz RTC/LSE crystal.

## 5. STM32 Programming, Debugging & UART

### A. Onboard debug path

The debug path is designed as follows:

`PC → J2 USB-C → U1 STM32F103 → SWD → U3 STM32F407`

| Function | STM32F103 (U1) | STM32F407 (U3) |
| --- | --- | --- |
| SWDIO | PB14 | PA13 |
| SWCLK | PB13 | PA14 |
| Target reset | PB0 | NRST |
| UART to the main MCU | PA2 / USART2_TX | PD9 / USART3_RX |
| UART from the main MCU | PA3 / USART2_RX | PD8 / USART3_TX |

**Check the pins of U1 and U3 and the net names against the released schematic** before you change the firmware or the PCB. The SWD and UART lines are designed for debugging and a Virtual COM port. **This does not mean that a PC already detects the board as an ST-LINK.**

### B. First-time programming of debug MCU

**J1 is the header that programs U1 (STM32F103) itself.** A new STM32F103 has no firmware, so the first time you need an **external SWD probe** to flash the probe firmware. Do not mistake J1 for a debug port of the STM32F407: U3 has no SWD header of its own and is programmed through U1.

### C. ESP32-C3 UART

The schematic has two UART lines between the main MCU and the ESP32-C3, through **JP1/JP2**:

| STM32F407 | ESP32-C3 | Signal direction |
| --- | --- | --- |
| PD5 / USART2_TX | GPIO6 (RX, set by firmware) | STM32 → ESP32 |
| PD6 / USART2_RX | GPIO7 (TX, set by firmware) | ESP32 → STM32 |

Close JP1/JP2 to connect the UART. The ESP32-C3 can assign UART signals through its GPIO Matrix, so the firmware must set the correct pins, baud rate and protocol. The logic level is **3.3 V**.

## 6. Debugger Firmware — dap42 / CMSIS-DAP

The source code is in [`firrmware_STLINKV2/`](firrmware_STLINKV2/). **The folder name is kept exactly as in the project, including the spelling `firrmware`.**

> [!IMPORTANT]
> This is the source code of **[dap42](https://github.com/devanlai/dap42)**, a CMSIS-DAP firmware, **not the official ST-LINK/V2 firmware**. dap42 has several STM32F103 configurations for different boards. The one that fits this board is `STLINKV2-1`: its debug pins, USB `RENUM`, LED, HSE and UART match U1 in the schematic.

### Firmware Contents

| Path | Contents |
| --- | --- |
| [`firrmware_STLINKV2/src/`](firrmware_STLINKV2/src/) | CMSIS-DAP and USB source code, MCU configuration |
| [`firrmware_STLINKV2/src/targets.mk`](firrmware_STLINKV2/src/targets.mk) | List of build targets |
| [`firrmware_STLINKV2/Makefile`](firrmware_STLINKV2/Makefile) | Build system |
| [`firrmware_STLINKV2/openocd/`](firrmware_STLINKV2/openocd/) | OpenOCD configuration examples |
| [`firrmware_STLINKV2/FLASHING.md`](firrmware_STLINKV2/FLASHING.md) | Upstream flashing guide |
| [`firrmware_STLINKV2/LICENSE`](firrmware_STLINKV2/LICENSE) | License of the firmware source |

### Building the Firmware (Ubuntu)

The repository **does not include `firrmware_STLINKV2/libopencm3/`**, so download this dependency before you build.

```bash
sudo apt update
sudo apt install git make python3 gcc-arm-none-eabi libnewlib-arm-none-eabi

cd firrmware_STLINKV2
git clone https://github.com/libopencm3/libopencm3.git libopencm3
git -C libopencm3 checkout 3a85f91ed8bfe3322cda4ccec63eae2717f67f00

# DAP103-NUCLEO is the build of the STLINKV2-1 configuration
make DAP103-NUCLEO.bin
```

> [!CAUTION]
> **Flash only `build/DAP103-NUCLEO.bin` to U1.** Builds for other boards, such as `DAP103-BLUEPILL.bin`, use different pins. The firmware builds successfully but has **not been run on a real board yet**, so test the USB pull-up `RENUM`, SWD and the UART on the first prototype.

More information: [dap42 upstream](https://github.com/devanlai/dap42) · [libopencm3](https://github.com/libopencm3/libopencm3) · [OpenOCD](https://openocd.org/).

## 7. ESP32-C3 Wi-Fi & Bluetooth LE

The **ESP32-C3-WROOM-02 (U4)** provides **2.4 GHz Wi-Fi and Bluetooth Low Energy**. The ESP32-C3 **does not support Bluetooth Classic**.

- **J13 (`ESP32_UART0_PROG`)**: UART0 pins for programming and testing the module.
- **JP1/JP2**: UART jumpers to the STM32F407.
- Wi-Fi/BLE data transfer needs separate firmware for the ESP32-C3. **The repository has no application firmware for U3 or U4 yet.**
- The placement of the ESP32-C3 antenna must follow the keep-out area: no copper pour and no metal in the restricted area given in the module documentation.

## 8. Project Structure

```text
STM32F407VGTx_wifi/
├── README.md
├── STM32F407VGTx_wifi.kicad_pro      # KiCad project
├── STM32F407VGTx_wifi.kicad_sch      # Root schematic: STM32F407
├── STLINK.kicad_sch                  # Sheet: STM32F103 debug probe, USB
├── POWER.kicad_sch                   # Sheet: 3.3 V buck
├── WIFI_ESP32.kicad_sch              # Sheet: ESP32-C3
├── STM32F407VGTx_wifi.kicad_pcb      # 4-layer PCB
├── schematic.pdf                     # PDF schematic
├── Images/
│   ├── board_3D(1).png              # 3D top view
│   ├── board_3D(2).png              # 3D isometric view
│   ├── board_3D(3).png              # 3D supplementary view
│   ├── F_cu.png                     # Front copper
│   ├── in1.png                      # Inner copper layer 1
│   ├── in2.png                      # Inner copper layer 2
│   ├── B_cu.png                     # Back copper
│   ├── ALL_layers.png               # All layers overview
│   └── footprint.png                # Component placement
├── production/
│   ├── STM32F407VGTx_wifi.zip       # Gerber + drill files (4 layers)
│   ├── bom.csv                      # Bill of materials
│   ├── positions.csv                # Component positions
│   ├── designators.csv              # Designator list
│   └── netlist.ipc                  # IPC netlist
├── sym-lib-table                    # Points KiCad to lib/symbols
├── fp-lib-table                     # Points KiCad to lib/footprints
├── lib/
│   ├── symbols/                     # Schematic symbols
│   ├── footprints/                  # PCB footprints
│   ├── 3dmodels/                    # STEP models
│   └── README.md                    # Sources and licenses
└── firrmware_STLINKV2/              # Upstream dap42 CMSIS-DAP source
    ├── src/
    ├── openocd/
    ├── drivers/
    ├── Makefile
    ├── FLASHING.md
    ├── LICENSE
    └── README.md
```

> `Images/` starts with a **capital I**, while `in1.png` and `in2.png` are lowercase. Paths on GitHub are case-sensitive.

### Quick Links

| Resource | Link |
| --- | --- |
| KiCad PCB | [STM32F407VGTx_wifi.kicad_pcb](STM32F407VGTx_wifi.kicad_pcb) |
| KiCad schematic | [STM32F407VGTx_wifi.kicad_sch](STM32F407VGTx_wifi.kicad_sch) |
| Schematic PDF | [schematic.pdf](schematic.pdf) |
| Gerber + Drill ZIP | [production/STM32F407VGTx_wifi.zip](production/STM32F407VGTx_wifi.zip) |
| BOM | [production/bom.csv](production/bom.csv) |
| Placement | [production/positions.csv](production/positions.csv) |
| Full images | [Images/](Images/) |
| CMSIS-DAP firmware source | [firrmware_STLINKV2/](firrmware_STLINKV2/) |
| Symbol, footprint, 3D library | [lib/](lib/) |

> [!WARNING]
> **`production/` still holds the files exported from the old layout on 2 November 2026. They do not match the current PCB.** Do not use them to order boards. Export new Gerber, drill, BOM and placement files from `STM32F407VGTx_wifi.kicad_pcb`.

### Opening the Project in KiCad 10

1. Download or clone the repository and keep the folder structure unchanged.
2. Open `STM32F407VGTx_wifi.kicad_pro` with **KiCad 10**.
3. No extra libraries are needed: the symbols, footprints and 3D models are all in [`lib/`](lib/), and the project already points there.
4. Open the Schematic Editor → **Inspect → Electrical Rules Checker (ERC)**.
5. Open the PCB Editor → **Inspect → Design Rules Checker (DRC)**, then check the netlist and the manufacturing rules again before you export new Gerber files.

## 9. Verification Checklist

- [x] KiCad 10 project with a complete schematic.
- [x] PCB with **4 copper layers**: `F.Cu`, `In1.Cu`, `In2.Cu`, `B.Cu`.
- [x] Three 3D images, four copper layer images, a combined image and a footprint image.
- [x] Gerber, drill, BOM, component position and IPC netlist files (from the old layout, see the warning in section 8).
- [x] STM32F407VGTx, STM32F103CBTx, ESP32-C3 and AP63300WU-7 power supply design.
- [x] USBLC6-2SC6 ESD protection on the USB lines.
- [x] dap42/CMSIS-DAP source code as a reference for the debug circuit.
- [x] ERC with 0 errors and 0 warnings. DRC with 0 errors, 0 unconnected items and 4 silkscreen warnings, where U4 and J2 cross the board edge.
- [ ] Confirm that the footprints, pin numbers, 3D models, pad positions and BOM match the parts to be ordered.
- [ ] Check USB Type-C/CC, `RENUM`, VBUS protection and the current available from a real USB port.
- [ ] Confirm the 8 MHz HSE, VCAP, boot/reset, SWD and UART on a prototype.
- [ ] Flash the CMSIS-DAP firmware to U1, then test programming and debugging of U3.
- [ ] Complete the STM32F407 and ESP32-C3 firmware and test Wi-Fi/BLE on real hardware.
- [ ] Test the assembled PCB: temperature, supply stability and noise.

## 10. Safety & Licensing

- The MCU, SWD, UART and ESP32-C3 pins use **3.3 V** logic. Do not apply 5 V signals to pins that are not 5 V tolerant.
- High loads over USB need a suitable current limit. **The 3 A rating of the buck does not guarantee that the USB source can supply 3 A.**
- The production files are **design documents** and do not replace a hardware test report.
- **Hardware:** the repository has no `LICENSE` file for the schematic, the PCB or the design images. Being public on GitHub does not automatically make it open-source hardware.
- **Firmware:** dap42 is a third-party project. Keep the licenses and copyright notices in [`firrmware_STLINKV2/LICENSE`](firrmware_STLINKV2/LICENSE) and in the related components.

---

**Designed by Phan Huynh Van Do** · **Hardware Rev 1.0** · **2026**

*STM32F407 Wi-Fi & Bluetooth Development Board — integrated debug, wireless connectivity and flexible embedded development.*
