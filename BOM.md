# LED Display — Bill of Materials

A desk LED ticker: a 64×32 RGB LED panel driven by a custom ESP32-S3 controller PCB, in a 3D-printed PLA case with a smoked acrylic front.

## 1. Purchased parts

| # | Part | Qty | Source | Unit price | Notes |
|---|------|-----|--------|-----------:|-------|
| 1 | Waveshare RGB LED Matrix Panel, P4 (4 mm pitch), 64×32, HUB75, 1/16 scan | 1 | [Amazon B0B2ZC85KN](https://www.amazon.com/dp/B0B2ZC85KN) | $29.99 | 256 × 128 mm. Includes 16-pin ribbon cable and power cable. Up to 20 W (5 V, 4 A). |
| 2 | Smoked grey acrylic sheet, 11⅞″ × 11⅞″ × ⅛″ | 1 | [Amazon B00N58O9K6](https://www.amazon.com/dp/B00N58O9K6) | $11.37 | Cut to ~10.1″ × 5.1″ for the front window. |
| 3 | HANGLIFE M3 brass heat-set threaded inserts (100 pcs) | 1 pack | [Amazon B0CS6VZYL8](https://www.amazon.com/dp/B0CS6VZYL8) | $8.99 | Pressed into the PLA case for the panel and PCB mounts. |
| 4 | Custom controller PCB, assembled (see section 2) | 1 (min. order 5) | [JLCPCB](https://jlcpcb.com) | ~$25–45 per order (est.) | 2-layer, 1.6 mm, assembled top side. |

**Already owned:** M3 socket head screws, PLA filament, USB-C wall charger (5 V, 3 A or more).

**Total (parts 1–3):** $50.35, plus the PCB order.

Amazon prices are as listed on 2026-12-13 and change often. The PCB cost is an estimate that depends on component stock and shipping.

## 2. Controller PCB components

These parts go on the custom board and are placed by the PCB assembler. Footprints are KiCad standard library names.

| Ref | Part | Value / MPN | Footprint | Qty | Purpose |
|-----|------|-------------|-----------|----:|---------|
| U1 | ESP32-S3 Wi-Fi module | ESP32-S3-WROOM-1-N8R2 (Espressif) | RF_Module:ESP32-S3-WROOM-1 | 1 | Microcontroller with Wi-Fi and native USB (GPIO19/20), so no USB-serial chip is needed. |
| U2 | 3.3 V LDO regulator, 600 mA | AP2112K-3.3TRG1 (Diodes Inc.) | Package_TO_SOT_SMD:SOT-23-5 | 1 | Powers the ESP32 from USB 5 V. |
| U3, U4 | Octal bus transceiver, HCT logic | SN74HCT245PWR (TI) | Package_SO:TSSOP-20_4.4x6.5mm_P0.65mm | 2 | Shifts the 3.3 V ESP32 signals to 5 V for the panel. 16 channels cover the 13 HUB75 signals, plus E for a future 64×64 panel. |
| U5 | USB ESD protection | USBLC6-2SC6 (ST) | Package_TO_SOT_SMD:SOT-23-6 | 1 | Protects USB D+/D−. |
| J1 | USB-C receptacle, USB 2.0 | USB4105-GF-A (GCT) | Connector_USB:USB_C_Receptacle_GCT_USB4105-xx-A_16P_TopMnt_Horizontal | 1 | Power in and programming. |
| J2 | HUB75 connector, 2×8 pin socket, 2.54 mm | Generic female header | Connector_PinSocket_2.54mm:PinSocket_2x08_P2.54mm_Vertical | 1 | Plugs straight into the panel's HUB75 input. |
| J3 | 2-pin screw terminal, 5.08 mm | Generic | TerminalBlock:TerminalBlock_bornier-2_P5.08mm | 1 | 5 V out to the panel's power cable. |
| R1, R2 | Resistor | 5.1 kΩ, 0603 | Resistor_SMD:R_0603_1608Metric | 2 | USB-C CC pull-downs, so chargers supply 5 V. |
| R3 | Resistor | 10 kΩ, 0603 | Resistor_SMD:R_0603_1608Metric | 1 | EN (reset) pull-up. |
| R4 | Resistor | 1 kΩ, 0603 | Resistor_SMD:R_0603_1608Metric | 1 | Power LED current limit. |
| R5 | Resistor (optional) | 10 kΩ, 0603 | Resistor_SMD:R_0603_1608Metric | 1 | Light-sensor load. |
| C1, C2 | Capacitor, X5R | 10 µF, 0805 | Capacitor_SMD:C_0805_2012Metric | 2 | Regulator input and output. |
| C3 | Capacitor, X7R | 1 µF, 0603 | Capacitor_SMD:C_0603_1608Metric | 1 | EN reset delay (with R3). |
| C4–C6 | Capacitor, X7R | 0.1 µF, 0603 | Capacitor_SMD:C_0603_1608Metric | 3 | Decoupling for U1, U3, U4. |
| C7 | Electrolytic capacitor | 470 µF, 10 V | Capacitor_SMD:CP_Elec_8x10 | 1 | Bulk capacitance on the 5 V rail for panel current spikes. |
| SW1, SW2 | Tactile switch, SMD | Generic 4 × 4 mm | Button_Switch_SMD:SW_SPST_TL3342 | 2 | RESET (EN) and BOOT (GPIO0). |
| D1 | LED, green | 0603 | LED_SMD:LED_0603_1608Metric | 1 | Power indicator. |
| Q1 | Ambient light sensor (optional) | ALS-PT19-315C (Everlight) | OptoDevice:Everlight_ALS-PT19 | 1 | Auto-brightness. |
| H1–H4 | Mounting holes | M3 | MountingHole:MountingHole_3.2mm_M3 | 4 | Screw to heat-set inserts in the case. |

## 3. Design notes

- **5 V path:** USB-C → J1 → C7 → J3 (panel power). Use traces at least 1.5 mm wide, or a copper pour. The panel can draw up to 4 A at full white, but scrolling text at normal brightness draws far less.
- **HUB75 signals (64×32, 1/16 scan):** R1, G1, B1, R2, G2, B2, A, B, C, D, CLK, LAT, OE. Route E as well, so the same board can drive a 64×64 panel.
- **'245 wiring:** VCC to 5 V, DIR tied high (A→B), OE tied low (always enabled). The A side takes the ESP32 pins, the B side goes to J2.
- **Antenna:** keep copper, ground pour and components out from under and in front of the antenna end of U1, and put it at a board edge.
- **Firmware:** ESP32-HUB75-MatrixPanel-DMA (Arduino) lets you assign any GPIOs, so pick pins that make routing easy. Avoid GPIO 0 (boot strap), 19/20 (USB), 26–32 (module flash), and 33–37 (PSRAM on octal-PSRAM variants; fine on N8R2).
