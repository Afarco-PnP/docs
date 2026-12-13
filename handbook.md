# OpenPnP Handbook for the AFARCO PnP

> This page mirrors the [AFARCO documentation](https://afarco.com/docs). The website has the latest version: [afarco.com/docs/handbook](https://afarco.com/docs/handbook)

*Part 2 · OpenPnP 2.6 user guide for machine operators · Version 2.0 · December 2026*

> [!NOTE]
> **In this chapter**
>
> - The handbook is for operators of an installed and calibrated AFARCO PnP running OpenPnP 2.6.
> - A job goes through **six steps**: export the position file, create the board, complete parts/packages, load feeders, create the job, run it.
> - Read every **WARNING** and **IMPORTANT** box before acting.

## 1.1 Scope and audience

From opening the software to placing the first board: what is on the screen, what each tab is for, how to load the AF Feeder, and the steps to build a complete job.

**Table 1.1.** Scope of the handbook

| Item | Details |
|---|---|
| **Intended for** | Operators of a machine that is already installed and calibrated |
| **Machine** | AFARCO PnP · 2 nozzle · AF Feeder |
| **Software** | OpenPnP 2.6 with the AFARCO configuration supplied with the machine |
| **Convention** | Button names are kept in English, exactly as they appear on screen |

## 1.2 The overall workflow of a job

OpenPnP has no “do everything” button. To have the machine place a board, you prepare the data in the order below. Each step has its own chapter in this handbook. The file column shows where the data of that step is stored.

**Table 1.2.** The six steps to prepare and run a job

| Step | What to do | Data stored in | See |
|---|---|---|---|
| 1 | **Export the component position file**<br />From your PCB design software (KiCad, Altium, EAGLE…), export a file with the coordinates, rotation and side of every component. | `.pos · .csv` | [Chapter 5](https://afarco.com/docs/handbook/boards) |
| 2 | **Create the Board, import placements**<br />In the Boards tab, create a new board and import the position file. OpenPnP builds the placement list and creates any missing parts. | `.board.xml` | [Chapter 5](https://afarco.com/docs/handbook/boards) |
| 3 | **Complete Parts and Packages**<br />Enter the height of each part and choose suitable nozzle tips for each package. | `parts.xml · packages.xml` | [Chapter 6](https://afarco.com/docs/handbook/parts-and-packages) |
| 4 | **Load the AF Feeders**<br />Fit the reel into an AF Feeder, set its address to the slot number, assign the part to that feeder in OpenPnP, then test Feed and Pick. | `machine.xml` | [Chapter 7](https://afarco.com/docs/handbook/feeders) |
| 5 | **Create the Job: single PCB or panel**<br />In the Job tab, add a board, or a panel built in the Panels tab. Put the board on the machine and tell OpenPnP where it is, using the camera and the fiducials. | `.job.xml · .panel.xml` | [Chapter 9](https://afarco.com/docs/handbook/jobs-and-panels) |
| 6 | **Run and monitor**<br />Press Start, step through with Step for a trial run, and handle errors if the machine stops. | `Job tab · Log tab` | [Chapter 10](https://afarco.com/docs/handbook/running-jobs) |

> [!TIP]
> **Where does Vision fit in?**
>
> Vision ([Chapter 8](https://afarco.com/docs/handbook/vision)) is not a separate step. The machine uses it in step 5 to find the fiducials and in step 6 to align parts with the bottom camera. Usually you only need to touch it when the machine reports a recognition error.

> [!TIP]
> **Practise on the simulator first**
>
> On a computer without the AFARCO configuration, a fresh OpenPnP installation runs a simulated machine with virtual cameras and a sample job (see `Help › Quick Start`). Beginners can practise Chapters 3 to 6 and [Chapter 9](https://afarco.com/docs/handbook/jobs-and-panels) there without touching the real machine.

## 1.3 Conventions used in this handbook

The handbook uses a fixed set of symbols and formats so you can recognise each kind of information at a glance. Read every WARNING and IMPORTANT box before following a procedure.

**Table 1.3.** Symbols and formatting used in this handbook

| Symbol | Meaning |
|---|---|
| **WARNING** (red box) | Risk of a crash, machine damage or injury. Must be followed. |
| **IMPORTANT** (orange box) | A condition for the job to run correctly, or a common mistake if skipped. |
| **TIP** (green box) | A faster way of working or extra explanation. Can be skipped at first. |
| `Machine › Home` | Name of a button, menu or field on the OpenPnP screen. The › sign joins menu levels. |
| <kbd>Ctrl+E</kbd> | A key or key combination. |
| `machine.xml` | A file or folder name, coordinates or a value to enter. |
| ① | Orange number on a screenshot, matching the legend right below the picture. |

The handbook keeps the English button names so you can match them exactly on screen.

Every interface picture was captured directly from OpenPnP 2.6 on the computer that drives the AFARCO PnP, with the machine switched off. The numbered orange circles on a picture match the legend right below it. Because the machine was off, the camera view shows a red X and some buttons are greyed out.

## Quick finder: I want to…

| I want to… | See section |
|---|---|
| Switch on and prepare at the start of a shift | [4.1](https://afarco.com/docs/handbook/machine-operation#s-4-1) |
| Understand how Part, Package, Board and Job differ | [2.1](https://afarco.com/docs/handbook/core-concepts#s-2-1), [2.2](https://afarco.com/docs/handbook/core-concepts#s-2-2) |
| Bring a new product into OpenPnP | [5.1](https://afarco.com/docs/handbook/boards#s-5-1), [5.3](https://afarco.com/docs/handbook/boards#s-5-3) |
| Enter component heights, choose nozzle tips | [6.1](https://afarco.com/docs/handbook/parts-and-packages#s-6-1), [6.3](https://afarco.com/docs/handbook/parts-and-packages#s-6-3) |
| Change the tip on N1 or N2 | [6.3.1](https://afarco.com/docs/handbook/parts-and-packages#s-6-3-1) |
| Set the address and settings of an AF Feeder | [7.2](https://afarco.com/docs/handbook/feeders#s-7-2), [7.3](https://afarco.com/docs/handbook/feeders#s-7-3) |
| Load a new reel | [7.5](https://afarco.com/docs/handbook/feeders#s-7-5) |
| Use cut tape strips or trays | [7.6](https://afarco.com/docs/handbook/feeders#s-7-6) |
| Fix part or fiducial recognition errors | [8.4](https://afarco.com/docs/handbook/vision#s-8-4), [8.5](https://afarco.com/docs/handbook/vision#s-8-5) |
| Create a job for a single PCB | [9.2](https://afarco.com/docs/handbook/jobs-and-panels#s-9-2) |
| Locate a board or panel on the machine bed | [9.3](https://afarco.com/docs/handbook/jobs-and-panels#s-9-3) |
| Create a panel and skip a bad board | [9.4](https://afarco.com/docs/handbook/jobs-and-panels#s-9-4), [9.5](https://afarco.com/docs/handbook/jobs-and-panels#s-9-5) |
| Fix placements showing Missing Feeder, Part Height… | [9.6](https://afarco.com/docs/handbook/jobs-and-panels#s-9-6) |
| Run a job safely for the first time | [10.2](https://afarco.com/docs/handbook/running-jobs#s-10-2) |
| Handle stops and error messages | [10.3](https://afarco.com/docs/handbook/running-jobs#s-10-3), [10.4](https://afarco.com/docs/handbook/running-jobs#s-10-4) |
| Do a final check before pressing Start | [B](https://afarco.com/docs/handbook/pre-run-checklist) |
| Back up the machine configuration | [C](https://afarco.com/docs/handbook/configuration-files) |

*Handbook written in November 2026 for the AFARCO PnP, based on the machine’s OpenPnP 2.6 configuration, afarco.com, and the OpenPnP wiki and source code. Interface screenshots were taken on 23 November 2026 from OpenPnP 2.6 (build dated 1 March 2026) on the computer that drives the AFARCO machine. After an OpenPnP upgrade, some buttons or column names may change.*
