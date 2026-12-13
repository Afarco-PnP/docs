# First Job with the Demoboard

> This page mirrors the [AFARCO documentation](https://afarco.com/docs). The website has the latest version: [afarco.com/docs/first-job](https://afarco.com/docs/first-job)

*0603 and 0805 resistors · OpenPnP 2.6 · AFARCO-DEMO-BOARD-V1 · December 2026*

![The AFARCO Demoboard with the parts of this guide placed](first-job/images/cover-board.jpg)

| Item | Value |
|---|---|
| **Machine** | AFARCO PnP |
| **Software** | OpenPnP 2.6 |
| **Board** | AFARCO-DEMO-BOARD-V1 |
| **Parts placed** | 32 resistors: 16 × 0603, 16 × 0805 |
| **Nozzle** | N1 with the N065 tip |
| **Feeders** | 2 × AF Feeder 8 mm: slot 1 = 0603, slot 2 = 0805 |
| **Time** | About 1 hour the first time |

This guide takes you from a calibrated AFARCO PnP to your first placed parts on the AFARCO Demoboard. Each step shows the real OpenPnP screen, with numbered red marks that match the text under the picture.

> [!NOTE]
>
> **To save time and parts, this setup places only the 0603 and 0805 resistors: 32 parts in the two test rosettes.** All other positions on the board (0402, 1206, SOT-23, SMA diodes, LEDs, ICs) are disabled in the job. Step [B4](https://afarco.com/docs/first-job/create-job#b4) shows how.

## What you need

| Item | Notes |
|---|---|
| AFARCO Demoboard | AFARCO-DEMO-BOARD-V1 (AFARCO DEMO BOARD REV 1), 4 fiducials near the corners |
| Component reels | One reel of 0603 resistors and one reel of 0805 resistors, 8 mm tape |
| AF Feeder 8 mm × 2 | Slot 1 = 0603, slot 2 = 0805 |
| Nozzle | Only nozzle **N1**, fitted with the **N065** tip |
| Double-sided tape | Holds the parts on the bare board instead of solder paste |
| Placement file | `Pick Place for AFARCO-DEMO-BOARD-V1-TOP-LAYER.csv` (Altium export) |
| Software | OpenPnP 2.6 with your machine's AFARCO configuration, connected and calibrated |

Plan on about 1 hour the first time.

## Workflow at a glance

| Part | What you do | Result |
|---|---|---|
| **A** Prepare the hardware | Tape the board, put the board and the feeders on the machine | Board fixed, fiducials visible |
| **B** Create the job | Import the placement file, keep only 0603 and 0805 | Job with 32 parts and 4 fiducials |
| **C** Locate the board | Home, check Z, set the origin, set up the fiducials | OpenPnP knows where the board is |
| **D** Parts and nozzle | Part heights, N065 tip, tip calibration | Nozzle ready for 0603 and 0805 |
| **E** AF Feeders | Assign parts, teach the pick, test pick and bottom vision | Parts picked and aligned |
| **F** Start the job | Final check, step through, run | 32 parts placed |

## How to read this guide

| Mark | Meaning |
|---|---|
| Red numbered badge (1, 2, 3…) | Matches the numbered item in the text or list under the picture |
| **Bold text** | A button, tab, field or menu in OpenPnP |
| `Code text` | A value to type, or a file or part name |
| Red icon / blue icon buttons | Red = move the camera or nozzle **to** a position. Blue = **capture** the current position |
| **Note** box | Important note |
| **Good result** box | Expected result: check it before you go on |

## Files for this guide

- [Pick Place for AFARCO-DEMO-BOARD-V1-TOP-LAYER.csv](https://afarco.com/docs-files/first-job/AFARCO-DEMO-BOARD-V1-TOP-LAYER-pick-place.csv): Altium placement file of the Demoboard (Part B) (CSV, 16 KB)
- [AFARCO fiducial pipeline - circular symmetry.xml](https://afarco.com/docs-files/first-job/AFARCO-fiducial-pipeline-circular-symmetry.xml): Fiducial pipeline to paste into OpenPnP (C4.5) (XML, 2 KB)
- [AFARCO PnP – First Job with the Demoboard (PDF)](https://afarco.com/docs-files/first-job/AFARCO-PnP-First-Job-with-the-Demoboard-EN.pdf): This guide as a printable PDF (PDF, 4.8 MB)
