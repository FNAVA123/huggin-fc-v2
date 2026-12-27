# HUGGIN FC V2

Diseñé **HUGGIN FC V2** como evolución directa de [HUGGIN FC V1](https://github.com/FNAVA123/huggin-fc-v1) hacia el estándar de **36 × 36 mm** (patrón **30,5 × 30,5 mm M3**) para drones de 5 pulgadas, con **ensamble SMT 100 % en una sola cara (Top)** para reducir costos de fabricación en JLCPCB y una cara inferior completamente limpia dedicada al emblema táctico del cuervo.

Reúne un **STM32F405RGT6**, IMU **BMI270**, barómetro **DPS310**, magnetómetro **QMC5883L**, regulador LDO **ME6211 (3,3 V)** y alimentación directa por **USB-C (`VBUS`)** sobre una PCB de cuatro capas en máscara azul real con acabado ENIG.

![HUGGIN FC V2 azul montada sobre un ESC 4 en 1 en el centro de un chasis de carbono de 5 pulgadas con periféricos conectados](docs/macro.jpg)

**Prototipo en fase de diseño.** Las vistas del chasis son renders ilustrativos de integración mecánica y cableado sobre banco de trabajo; las vistas de placa, capas y archivos de fabricación salen directamente de KiCad 10. La electrónica sigue pendiente de pruebas en banco y de vuelo.

[Modelo STEP](docs/HUGGIN_FC_V2.step) · [Esquema eléctrico](docs/esquema.pdf) · [Archivos JLCPCB](jlcpcb/) · [Conectores](#conectores) · [Verificación](#verificación)

---

## Montaje en un dron de 5 pulgadas

Para validar el acceso al puerto USB-C, el pulsador `BOOT` y la salida ordenada de los arneses JST (ESC 4 en 1, GPS, Raspberry Pi Pico y alimentación), se integró el diseño en un chasis de carbono de 5 pulgadas con pila estándar **30,5 × 30,5 mm**.

| Chasis cerrado | Acceso superior y arneses conectados |
| :---: | :---: |
| [![Vista general del dron de 5 pulgadas con la pila HUGGIN FC V2](docs/drone.jpg)](docs/drone.jpg) | [![Vista superior sin tapa mostrando la HUGGIN FC V2 conectada a ESC, GPS y Raspberry Pi Pico](docs/open.jpg)](docs/open.jpg) |

Los conectores JST (`ESC`, `PICO`, `GPS`, `PWR`), el puerto `USB-C` y el botón `BOOT` quedan accesibles en el perímetro superior, eliminando el montaje a doble cara y facilitando el mantenimiento sin desmontar la pila del ESC.

---

## Diseño de la placa

![Vista isométrica 3D real de HUGGIN FC V2 en KiCad](docs/iso.png)

Toda la electrónica (**55 componentes SMD**) se concentró en la cara superior (`F.Cu`) agrupada por zonas funcionales (*Mini-Ciudad*) y optimizada para **JLCPCB PCBA** (**18 referencias Basic** y solo **9 Extended**). La cara inferior (`B.Cu`) queda libre de componentes con el emblema del cuervo en serigrafía blanca.

| Cara superior (`F.Cu`) | Cara inferior (`B.Cu`) |
| :---: | :---: |
| [![Cara superior 3D real en KiCad](docs/top.png)](docs/top.png) | [![Cara inferior 3D real en KiCad con emblema del cuervo](docs/bottom.png)](docs/bottom.png) |
| STM32F405, sensores, LDO 3,3 V, conectores JST, USB-C y BOOT | Libre de componentes · Emblema táctico en serigrafía blanca |

### Principales mejoras frente a V1

| Característica | HUGGIN FC V1 | HUGGIN FC V2 |
| :--- | :--- | :--- |
| Dimensiones y montaje | 28 × 28 mm · 20 × 20 mm | **36 × 36 mm · 30,5 × 30,5 mm (M3)** |
| Ensamble SMT | Doble cara (Top + Bottom) | **100 % una sola cara (Top)** |
| Alimentación USB-C | Solo datos (sin VBUS) | **Datos + alimentación directa por `VBUS` vía Schottky `B5819W`** |
| Regulación 3,3 V | Externa obligatoria | **LDO integrado `ME6211C33M5G-N` (3,3 V) con pour local y doble vía** |
| Programación | Conector SWD (`J1`) | **DFU nativo por USB-C + botón `BOOT` (`SW1`)** |
| Conector de potencia (`J2`) | Pads de soldadura | **JST-SH 3 pines (`SM03B-SRSS-TB`)** |
| Acabado y stackup | 4 capas | **4 capas `JLC04161H-7628` · Azul real · Serigrafía blanca · ENIG** |

### Especificaciones técnicas

| Característica | Especificación |
| :--- | :--- |
| Procesador | `STM32F405RGT6` · ARM Cortex-M4F · LQFP-64 (168 MHz) |
| Reloj externo | Cristal de 8 MHz (`X32258MOB4SI`) con condensadores de carga de 33 pF |
| Medición inercial (IMU) | Bosch `BMI270` · acelerómetro y giróscopo de 6 ejes (SPI1) |
| Presión atmosférica | Infineon `DPS310` (SPI2) |
| Magnetómetro | `QMC5883L` de 3 ejes (I²C1) *(o DNP para brújula externa por GPS)* |
| Regulador 3,3 V | `ME6211C33M5G-N` + protección inversa `B5819W` (`D3`) y ESD USB `BAV99` (`D1/D2`) |
| Dimensiones | 36 × 36 × 1,6 mm (esquinas redondeadas) |
| Montaje | 4 orificios de 3,2 mm para M3, patrón estándar 30,5 × 30,5 mm |
| Stackup PCB | 4 capas `JLC04161H-7628` (`F.Cu` – `In1.Cu GND` – `In2.Cu PWR` – `B.Cu GND`) |
| Conteo SMT (JLCPCB) | 55 componentes en Top · 27 líneas únicas (18 Basic, 9 Extended) |

---

## Arquitectura eléctrica y capas

- **`L1 (F.Cu)`**: Señales críticas (par diferencial USB-C con protección ESD, cristal de 8 MHz con anillo de guarda), bulevares HV ortogonales, **pistas de alta corriente de `0,50 mm`** en `VBUS`, `+5V` y `+3V3` (`U7`, `J2`, `C20`, `C21`, `CN1`, `U3`) y **polygon pours locales de `+5V` y `+3V3`** en la bahía de potencia SE, rodeados por pour de `GND`.
- **`L2 (In1.Cu)`**: **Plano interno de `GND` 100 % sólido e ininterrumpido** (`0` pistas de señal), ofreciendo referencia continua de baja impedancia a `0,21 mm` bajo toda la capa superior.
- **`L3 (In2.Cu)`**: **Plano interno sólido de `+3V3`** con troncal dedicada de `+5V` de **`0,50 mm`** (`PWR → GPS → PICO`) y doble vía de transferencia en la bahía de potencia.
- **`L4 (B.Cu)`**: Plano de `GND` con los cruces ordenados en arquitectura *Mini-Ciudad* (columna central paralela de 4 carriles para `/M1..M4`, bulevares HV puros y **15 vías de stitching `GND` simétricas** colocadas tras finalizar todas las pistas y pours).

| `F.Cu` (Top) | `In1.Cu` (GND sólido) | `In2.Cu` (`+3V3` / `+5V`) | `B.Cu` (Bottom) |
| :---: | :---: | :---: | :---: |
| [![F.Cu](docs/fcu.png)](docs/fcu.png) | [![In1.Cu](docs/in1.png)](docs/in1.png) | [![In2.Cu](docs/in2.png)](docs/in2.png) | [![B.Cu](docs/bcu.png)](docs/bcu.png) |

> **Alimentación.** Puedes energizar la controladora directamente por **USB-C** para flasheo DFU y pruebas en banco, o por **`J2` (`5 V` regulados)** desde un BEC/ESC. **No conectes una batería LiPo directamente a `J2`.** La señal `VBAT` del conector `U6` alimenta únicamente el divisor resistivo de telemetría (`R18/R19`).

---

## Conectores

Las señales se enumeran desde el pin 1. `TX` y `RX` se expresan desde el punto de vista del STM32. Verifica siempre el orden del arnés antes de energizar.

| Referencia | Interfaz | Orden de los pines |
| :--- | :--- | :--- |
| **`USB1`** | USB-C (`TYPE-C-31-M-12`) | Datos USB FS (`D+` / `D-`) + alimentación `VBUS` (5 V) · Flasheo DFU |
| **`U6`** | ESC 4 en 1 · JST-SH 8P | `VBAT` · `GND` · `CURR` · `ESC_TELEM (RX)` · `M1` · `M2` · `M3` · `M4` |
| **`U3`** | GPS · JST-SH 6P | `SCL` · `SDA` · `RX` · `TX` · `5 V` · `GND` |
| **`CN1`** | Expansión / Raspberry Pi Pico · JST-GH 4P | `RX` · `TX` · `GND` · `5 V` |
| **`J2`** | Alimentación auxiliar · JST-SH 3P | `5 V` · `GND` · `3,3 V` |
| **`SW1`** | Botón `BOOT` (`TS-1088`) | Entra en modo bootloader DFU por USB-C |

---

## Asignación de señales para firmware

| Función | Periférico | Pines del STM32 |
| :--- | :--- | :--- |
| `BMI270` (IMU) | `SPI1` | `PA5` SCK, `PA6` MISO, `PA7` MOSI, `PA4` CS, `PC4` INT1 |
| `DPS310` (Barómetro) | `SPI2` | `PB13` SCK, `PB14` MISO, `PB15` MOSI, `PB12` CS |
| `QMC5883L` (Magnetómetro) | `I²C1` | `PB8` SCL, `PB9` SDA |
| Bus auxiliar GPS | `I²C2` | `PB10` SCL, `PB11` SDA |
| GPS | `USART1` | `PA9` TX, `PA10` RX |
| Expansión / Pico | `USART2` | `PA2` TX, `PA3` RX |
| Telemetría ESC | `USART3` | `PC11` RX |
| Salidas de motor `M1`–`M4` | Temporizador | `PC6`, `PC7`, `PC8`, `PC9` |
| Tensión y corriente | `ADC` | `PC0` VBAT, `PC1` CURR |
| USB Full-Speed | `USB_OTG_FS` | `PA11` D−, `PA12` D+ |
| LED de estado | GPIO | `PC13` (`LED2` azul) · `LED1` verde (`3,3 V` power) |

---

## Verificación y archivos de fabricación

La placa se verificó en **KiCad 10** con reglas de fabricación para **JLCPCB 4 capas**:

- **ERC**: **`0` errores · `0` warnings** ([docs/ERC.txt](docs/ERC.txt)).
- **DRC + Paridad con esquemático**: **`0` errores · `0` warnings reales · `0` pistas sin conectar · `0` Via-in-Pad** ([docs/DRC.txt](docs/DRC.txt)).
- **Vías**: `145` vías pasantes verificadas en las 4 capas (`min 0,40 mm / 0,20 mm`, anillo anular `0,10 mm`).

### Contenido del repositorio

- `hardware/` — Proyecto completo de KiCad 10 (`.kicad_pro`, `.kicad_sch`, `.kicad_pcb`, `.kicad_dru`).
- `jlcpcb/` — Paquete listo para subir a JLCPCB: Gerbers 4 capas + taladros (`huggin_fc_v2_gerbers_4layer.zip`), `BOM` y `CPL` (100 % Top).
- `docs/` — Esquema en PDF, modelo 3D STEP, reportes ERC/DRC y renders de placa, capas y montaje.
