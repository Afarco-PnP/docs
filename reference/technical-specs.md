# Technical specifications

> This page mirrors the [AFARCO documentation](https://afarco.com/docs). The website has the latest version: [afarco.com/docs/reference/technical-specs](https://afarco.com/docs/reference/technical-specs)

Specifications of the **AFARCO PnP V3.4** desktop pick-and-place machine.

## Performance

| Item | Value |
|---|---|
| Machine style | 2 placement heads, independent Z-axis control |
| Placement rate | 1,600 CPH (vision on) · 2,200 CPH (vision off) |
| Placement repeatability | ±0.05 mm |

## Work area and motion

| Item | Value |
|---|---|
| Max. PCB size | 290 × 540 mm |
| X / Y / Z travel | X 600 mm · Y 620 mm · Z 38 mm |
| Nozzle rotation | ±360° |
| Frame | CNC-machined 6061 aluminum, linear guideways |

## Components, nozzles and feeders

| Item | Value |
|---|---|
| Component range | Min. 0201 · lead pitch 0.4 mm · BGA pitch 0.5 mm · max. 32 × 32 mm · max. height 20 mm |
| Nozzle type | Samsung CP45 |
| Nozzle changer | 6-position automatic station (3 left + 3 right). Delivered set up for manual tip changes, with the automatic tool changer disabled. |
| Feeders | 40-slot AF Feeder V2 for 8 / 12 / 16 mm tape (20 front + 20 rear) · strip feeders · tray feeders |

## Vision, control and software

| Item | Value |
|---|---|
| Cameras | 1 HD top camera · 1 HD bottom camera |
| Controller | LPC1769 MCU (120 MHz) on the Smoothie platform · TB6600 stepper drivers |
| Feeder communication | RS485 |
| Software | Native OpenPnP (OpenPnP 2.6 with the AFARCO configuration) |
| Computer | Ubuntu 22.04 LTS or later (24.04 recommended) or Windows 10/11 64-bit · at least 3 USB ports ([details](https://afarco.com/docs/getting-started/computer-requirements)) |
| Vacuum pump | −85 kPa · 24 VDC · 24 W |

## Electrical and physical

| Item | Value |
|---|---|
| Power supply | Mean Well LRS-350-24 · 24 VDC, 14.6 A · 350 W |
| AC input | 90–132 / 180–264 VAC, switch-selectable · 47–63 Hz |
| Machine dimensions | 750 (L) × 650 (W) × 450 (H) mm |
| Shipping carton | 75 × 65 × 25 cm · about 25 kg packed |

## Feeder slot allocation

| Feeder | Tape width | Slots per feeder |
|---|---|---|
| AF8 | 8 mm | 1 (up to 40 feeders) |
| AF12 | 12 mm | 2 |
| AF16 | 16 mm | 2 |

Slots 1–20 are on the front base, slots 21–40 on the rear base. See [AF Feeder V2](https://afarco.com/docs/reference/af-feeder-v2).

*Specifications may change without notice as the product is improved.*

- [AFARCO PnP V3.4 brochure](https://afarco.com/docs-files/AFARCO-PnP-V3.4-Brochure.pdf): Eight pages: key numbers, upgrades, specifications, box contents and support (PDF, 2.2 MB)
