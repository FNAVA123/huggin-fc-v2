<div align="center">

# HUGGIN FC V2

**High-Density 36 × 36 mm 4-Layer STM32F405 Flight Controller — Single-Sided SMT, USB-C VBUS Power & JLCPCB Turnkey Ready**

[![KiCad](https://img.shields.io/badge/KiCad-10.0-314CB0?style=flat-square&logo=kicad&logoColor=white)](hardware/)
[![MCU](https://img.shields.io/badge/MCU-STM32F405RGT6-03234B?style=flat-square&logo=stmicroelectronics&logoColor=white)](#hardware-specifications)
[![Stackup](https://img.shields.io/badge/PCB-4--Layer%20JLC04161H--7628-1E64C8?style=flat-square)](#4-layer-stackup--pcb-layout)
[![Assembly](https://img.shields.io/badge/SMT-100%25%20Single--Sided%20Top-2EA44F?style=flat-square)](jlcpcb/)
[![DRC](https://img.shields.io/badge/DRC%20%2F%20ERC-0%20Errors%20%7C%200%20Warnings-2EA44F?style=flat-square)](docs/DRC.txt)
[![Via-in-Pad](https://img.shields.io/badge/Via--in--Pad-0%20(Standard%20DFM)-2EA44F?style=flat-square)](docs/DRC.txt)

[3D Assembly](#mechanical-integration) · [Architecture](#system-architecture) · [PCB & Layers](#4-layer-stackup--pcb-layout) · [Pinout](#connectors--stm32-pinout) · [JLCPCB Manufacturing](#manufacturing--assembly-jlcpcb) · [Verification](#design-verification)

---

![HUGGIN FC V2 mounted on a 4-in-1 ESC inside a 5-inch TBS Source V carbon-fiber frame](docs/macro.jpg)

</div>

> **Status:** Design complete & DRC/ERC verified (`0` errors, `0` warnings). All 3D mechanical views are real CAD renders built from the native KiCad 10 `.glb` export and the open-source [TBS Source V](https://github.com/ps915/source_v) 5" frame STEP assembly in Blender Cycles (Metal GPU). Pending physical bench bring-up and flight validation.

---

## Overview

**HUGGIN FC V2** is a ground-up hardware redesign of [HUGGIN FC V1](https://github.com/FNAVA123/huggin-fc-v1), engineered for standard **30.5 × 30.5 mm (M3)** 5-inch FPV stacks with **100% single-sided Top SMT assembly** to minimize JLCPCB PCBA setup cost while maximizing signal integrity, power delivery, and serviceability.

### Key Engineering Improvements (V1 → V2)

| Parameter | HUGGIN FC V1 | HUGGIN FC V2 |
| :--- | :--- | :--- |
| **Form Factor & Mount** | 28 × 28 mm · 20 × 20 mm | **36 × 36 mm · 30.5 × 30.5 mm (M3)** |
| **SMT Assembly** | Double-sided (Top + Bottom) | **100% Single-Sided Top (55 parts)** |
| **BOM Optimization** | High Extended count | **18 JLCPCB Basic / 9 Extended** |
| **USB-C Power (`VBUS`)** | Data only (external supply required) | **Direct `VBUS` power via `B5819W` Schottky (`D3`)** |
| **3.3 V Regulation** | External 3.3 V required | **Onboard `ME6211C33M5G-N` LDO + local `+3V3` pour** |
| **Flashing / Debug** | External SWD header (`J1`) | **Native USB-C DFU + `BOOT` button (`SW1`)** |
| **Power Connector (`J2`)** | Bare solder pads | **JST-SH 3-Pin (`SM03B-SRSS-TB`)** |
| **High-Current Rails** | Standard trace widths | **`0.50 mm` `+3V3` / `+5V` / `VBUS` + dual transfer vias** |
| **Inner GND Plane (`In1.Cu`)** | Signal cuts | **100% Solid Unbroken GND Reference Plane (`0` tracks)** |
| **Finish & Aesthetics** | 4-Layer Blue | **Royal Blue Mask & FR4 · White Silk · ENIG · Bottom Raven** |

---

## System Architecture

```mermaid
flowchart LR
    subgraph PWR["Power Stage (0.50 mm Rails & Local Pours)"]
        USB["USB1 · USB-C\nData + VBUS 5V"] -->|VBUS| D3["D3 · B5819W\nSchottky"]
        J2["J2 · JST-SH 3P\n5V / GND / 3.3V"] --> RAIL5["+5V Bus\n(F.Cu Pour + In2.Cu 0.50 mm)"]
        D3 --> RAIL5
        RAIL5 --> U7["U7 · ME6211C33M5G-N\n3.3V LDO"]
        U7 --> RAIL3["+3V3 Plane\n(In2.Cu Solid + Local Pour)"]
    end

    subgraph MCU["Core Compute"]
        STM["U1 · STM32F405RGT6\nARM Cortex-M4F · 168 MHz"]
        X1["X1 · 8 MHz Crystal\n(33 pF Load Caps)"] --- STM
        SW1["SW1 · BOOT\nUSB-C DFU"] --> STM
    end

    subgraph SENS["Onboard Sensors"]
        IMU["U2 · BMI270\n6-Axis IMU"]
        BARO["U4 · DPS310\nBarometer"]
        MAG["U5 · QMC5883L\n3-Axis Compass"]
    end

    subgraph IO["External Peripherals"]
        ESC["U6 · ESC 4-in-1\nJST-SH 8P"]
        GPS["U3 · GPS + Ext Mag\nJST-SH 6P"]
        PICO["CN1 · Raspberry Pi Pico\nJST-GH 4P"]
        CAM["Front SPI Camera\nArducam OV2640 / Mega"]
    end

    USB <-->|"USB_OTG_FS + ESD (D1/D2)"| STM
    STM <-->|"SPI1 + INT1"| IMU
    STM <-->|"SPI2"| BARO
    STM <-->|"I2C1"| MAG
    STM <-->|"TIM M1–M4 · USART3 · ADC"| ESC
    STM <-->|"USART1 · I2C2 · +5V"| GPS
    STM <-->|"USART2 · +5V"| PICO
    PICO <-->|"SPI0 (CS/MOSI/MISO/SCK) · 3V3"| CAM
```

---

## Mechanical Integration

To verify mechanical clearance, USB-C accessibility, and harness routing before fabrication, the native KiCad 10 3D board was assembled on a **30.5 × 30.5 mm** two-level stack above a 4-in-1 ESC inside the open-source **TBS Source V** 5-inch carbon-fiber frame, complete with brushless motors, rear TPU GPS mount, front-bay **Raspberry Pi Pico** companion board, and a front-cage **Arducam SPI vision camera** (`OV2640` / `Mega 3MP`, M12 optics) wired over 6-pin `SPI0` directly to the Pico.

| Full 5" Assembly (Top Plate Installed) | Open Frame (Top Plate Removed) |
| :---: | :---: |
| [![Assembled 5-inch carbon-fiber drone](docs/drone.jpg)](docs/drone.jpg) | [![Open frame showing FC, ESC, GPS, and Pico harnesses](docs/open.jpg)](docs/open.jpg) |

| Two-Level 30.5 × 30.5 mm Stack Clearance | Native KiCad 10 Isometric 3D View |
| :---: | :---: |
| [![Side view of ESC + anodized standoffs + HUGGIN FC V2](docs/stack.jpg)](docs/stack.jpg) | [![KiCad 10 raytraced 3D isometric view](docs/iso.png)](docs/iso.png) |

---

## 4-Layer Stackup & PCB Layout

Built on the standard **JLCPCB `JLC04161H-7628` 1.6 mm** 4-layer stackup (`SIG – GND – PWR – GND`) routed on a **0.025 mm (`0.98 mil`)** precision grid using orthogonal HV-boulevard geometry, uniform 45° chamfers, and dedicated per-pad GND vias:

- **L1 (`F.Cu`)**: All 55 SMT components, ESD-protected USB-C differential pair, guarded 8 MHz crystal, `0.50 mm` high-current `VBUS`/`+5V`/`+3V3` rails, and local `+5V` / `+3V3` copper pours in the SE power bay.
- **L2 (`In1.Cu`)**: **100% unbroken solid `GND` reference plane** (`0` signal cuts) `0.21 mm` directly beneath `F.Cu`.
- **L3 (`In2.Cu`)**: Solid `+3V3` internal power plane with a dedicated `0.50 mm` `+5V` power trunk (`PWR → GPS → PICO`) and dual transfer vias.
- **L4 (`B.Cu`)**: Component-free `GND` plane with unified 4-lane parallel motor routing (`/M1..M4`), clean HV jumpers, **15 symmetric GND stitching vias** placed after all signal/power routing, and the **17.5 mm Tactical Raven** in white silkscreen.

| Top 3D View (`F.Cu`) | Bottom 3D View (`B.Cu`) |
| :---: | :---: |
| [![KiCad 3D Top](docs/top.png)](docs/top.png) | [![KiCad 3D Bottom](docs/bottom.png)](docs/bottom.png) |

| `L1 · F.Cu` | `L2 · In1.Cu (Solid GND)` | `L3 · In2.Cu (+3V3 / +5V)` | `L4 · B.Cu` |
| :---: | :---: | :---: | :---: |
| [![F.Cu](docs/fcu.png)](docs/fcu.png) | [![In1.Cu](docs/in1.png)](docs/in1.png) | [![In2.Cu](docs/in2.png)](docs/in2.png) | [![B.Cu](docs/bcu.png)](docs/bcu.png) |

---

## Hardware Specifications

| Subsystem | Part / Specification | Package | LCSC | JLCPCB Class |
| :--- | :--- | :--- | :---: | :---: |
| **MCU** | `STM32F405RGT6` (Cortex-M4F, 168 MHz, 1 MB Flash) | LQFP-64 | `C15742` | Extended |
| **Crystal** | `X32258MOB4SI` (8 MHz, 33 pF load caps) | SMD 3225 | `C115962` | Basic |
| **IMU** | Bosch `BMI270` (6-axis accel + gyro) | LGA-14 | `C2836813` | Extended |
| **Barometer** | Infineon `DPS310XTSA1` | LGA-8 | `C2682619` | Extended |
| **Magnetometer** | `QMC5883L` *(or DNP when using GPS compass)* | LGA-16 | `C976032` | Extended |
| **3.3 V LDO** | `ME6211C33M5G-N` (500 mA low-dropout regulator) | SOT-23-5 | `C82942` | Basic |
| **VBUS Protection** | `B5819W` Schottky (`D3`) + dual `BAV99` USB ESD (`D1/D2`) | SOD-123 / SOT-23 | `C8598` / `C2500` | Basic |
| **USB-C** | `TYPE-C-31-M-12` (16-pin, 5.1 kΩ CC1/CC2 pull-downs) | USB-C SMD | `C165948` | Extended |
| **BOOT Switch** | `TS-1088-AR02016` tactile switch (`SW1`) | SMD 4.5×3.4 mm | `C720477` | Basic |
| **Status LEDs** | `KT-0603G` (3.3 V Power) · `KT-0603B` (`PC13` Status) | 0603 | `C72043` / `C72041` | Basic |

---

## Connectors & STM32 Pinout

All pin orders are listed starting from **Pin 1**. `TX`/`RX` directions are referenced to the **STM32F405**.

### Connectors

| Ref | Port | Connector | Pinout (Pin 1 → N) |
| :---: | :--- | :--- | :--- |
| **`USB1`** | USB-C | `TYPE-C-31-M-12` | `D+`, `D−`, `VBUS (5 V)` · Native STM32 DFU |
| **`U6`** | ESC 4-in-1 | JST-SH 8P (`SM08B-SRSS-TB`) | `VBAT` · `GND` · `CURR` · `ESC_TELEM (RX)` · `M1` · `M2` · `M3` · `M4` |
| **`U3`** | GPS / Mag | JST-SH 6P (`SM06B-SRSS-TB`) | `SCL` · `SDA` · `RX` · `TX` · `+5V` · `GND` |
| **`CN1`** | Companion / Pico | JST-GH 4P (`SM04B-GHS-TB`) | `RX` · `TX` · `GND` · `+5V` |
| **`J2`** | Auxiliary Power | JST-SH 3P (`SM03B-SRSS-TB`) | `+5V` · `GND` · `+3V3` |
| **`SW1`** | Bootloader | Tactile (`TS-1088`) | Hold while plugging USB-C to enter DFU mode |

### STM32F405RGT6 Firmware Mapping

| Function | Peripheral | STM32 Pins |
| :--- | :--- | :--- |
| **BMI270 (IMU)** | `SPI1` | `PA5` SCK · `PA6` MISO · `PA7` MOSI · `PA4` CS · `PC4` INT1 |
| **DPS310 (Barometer)** | `SPI2` | `PB13` SCK · `PB14` MISO · `PB15` MOSI · `PB12` CS |
| **QMC5883L (Onboard Mag)** | `I2C1` | `PB8` SCL · `PB9` SDA |
| **External GPS Mag** | `I2C2` | `PB10` SCL · `PB11` SDA |
| **GPS Telemetry** | `USART1` | `PA9` TX · `PA10` RX |
| **Companion / Pico Link** | `USART2` | `PA2` TX · `PA3` RX |
| **ESC Telemetry** | `USART3` | `PC11` RX |
| **Motor Outputs (`M1`–`M4`)** | `TIM3` / `TIM8` | `PC6` (M1) · `PC7` (M2) · `PC8` (M3) · `PC9` (M4) |
| **Voltage & Current Sense** | `ADC1` | `PC0` VBAT (`R18/R19` divider) · `PC1` CURR |
| **USB Full-Speed** | `USB_OTG_FS` | `PA11` D− · `PA12` D+ |
| **Status Indicator** | `GPIO` | `PC13` (`LED2` Blue) · `LED1` Green (3.3 V rail) |

---

## Manufacturing & Assembly (JLCPCB)

All fabrication and assembly files are pre-generated in [`jlcpcb/`](jlcpcb/) and verified against JLCPCB 4-layer standard rules (zero extra POFV/via-in-pad charges):

1. Upload [`jlcpcb/huggin_fc_v2_gerbers_4layer.zip`](jlcpcb/huggin_fc_v2_gerbers_4layer.zip) with:
   - **Layers:** `4` · **Thickness:** `1.6 mm` · **Impedance Stackup:** `JLC04161H-7628`
   - **Solder Mask:** `Blue` · **Silkscreen:** `White` · **Surface Finish:** `ENIG`
2. Enable **PCB Assembly → Top Side Only (Economic PCBA)** and upload:
   - **BOM:** [`jlcpcb/huggin_fc_v2_bom_jlcpcb.csv`](jlcpcb/huggin_fc_v2_bom_jlcpcb.csv) (55 SMT parts: 18 Basic, 9 Extended)
   - **CPL:** [`jlcpcb/huggin_fc_v2_cpl_jlcpcb.csv`](jlcpcb/huggin_fc_v2_cpl_jlcpcb.csv)
3. *(Optional)* If `QMC5883L` (`C976032`) is out of stock, uncheck `U5` (DNP) in the JLCPCB BOM preview and use the external magnetometer on `U3` (`I2C2`).

---

## Design Verification

| Verification Gate | Result | Artifact |
| :--- | :---: | :--- |
| **KiCad 10 ERC** (`--severity-all`) | **`0` Errors · `0` Warnings** | [`docs/ERC.txt`](docs/ERC.txt) |
| **KiCad 10 DRC** (`--schematic-parity --all-track-errors`) | **`0` Errors · `0` Real Warnings · `0` Unconnected** | [`docs/DRC.txt`](docs/DRC.txt) |
| **4-Layer Via Connectivity & DFM Audit** | **`145 / 145` Vias Verified · `0` Via-in-Pad** | `0.40/0.20 mm` min |
| **Inner Plane Integrity** | **`In1.Cu` 100% Solid GND · `In2.Cu` Power Only** | `0` signal cuts |

### Bench Bring-Up Checklist
- [ ] Power initially through a current-limited supply or USB-C (`VBUS`) and confirm `LED1` (3.3 V) illuminates with no shorts.
- [ ] Hold `SW1 (BOOT)` while connecting USB-C and verify STM32 DFU enumeration (`0483:df11`).
- [ ] Verify SPI1 (`BMI270`), SPI2 (`DPS310`), and I2C1/I2C2 (`QMC5883L`/GPS) WHO_AM_I responses.
- [ ] Never apply raw LiPo voltage to `J2` (`+5V` regulated only); test all 4 motor outputs (`M1–M4`) with **propellers removed**.

---

## Repository Structure

```text
huggin-fc-v2/
├── hardware/
│   ├── huggin_fc_v2.kicad_pro       # KiCad 10 project & JLCPCB 4L netclasses
│   ├── huggin_fc_v2.kicad_sch       # Full orthogonal schematic (0 ERC)
│   ├── huggin_fc_v2.kicad_pcb       # 4-layer Mini-City PCB layout (0 DRC)
│   └── huggin_fc_v2.kicad_dru       # Custom JLCPCB design rules
├── jlcpcb/
│   ├── huggin_fc_v2_gerbers_4layer.zip  # 4L Gerbers + Excellon drills
│   ├── huggin_fc_v2_bom_jlcpcb.csv      # JLCPCB BOM (18 Basic / 9 Extended)
│   └── huggin_fc_v2_cpl_jlcpcb.csv      # 100% Top-side Pick-and-Place
├── docs/
│   ├── HUGGIN_FC_V2.step            # 3D mechanical STEP model
│   ├── esquema.pdf                  # Printable schematic PDF
│   ├── DRC.txt / ERC.txt            # KiCad 10 verification reports
│   └── macro.jpg, open.jpg, drone.jpg, stack.jpg, iso.png, top.png, bottom.png, fcu.png, in1.png, in2.png, bcu.png
└── README.md
```
