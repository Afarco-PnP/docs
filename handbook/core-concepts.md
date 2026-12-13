# 2. Core concepts

> This page mirrors the [AFARCO documentation](https://afarco.com/docs). The website has the latest version: [afarco.com/docs/handbook/core-concepts](https://afarco.com/docs/handbook/core-concepts)

> [!NOTE]
> **In this chapter**
>
> - A **Part** is a kind of component, a **Package** is its body; a **Board** is the board drawing, a **Job** is one production run.
> - Parts, Packages, Feeders and Vision belong to the **machine configuration** and are shared by every job.
> - Nozzles N1 and N2 **share one Z motor**: when one goes down, the other goes up.
> - `Save Job` and `Save Configuration` save different things.

Most of the confusion beginners have with OpenPnP comes from mixing up concepts with similar names: Part and Package, Board and Job, Nozzle and Nozzle tip. Once these are clear, every other tab is easy.

![Data relationship diagram: a Job holds board locations that point to Boards, and a Board holds Placements. A Placement uses a Part. A Part has a Package, a Package suits Nozzle tips, and a Nozzle tip fits on a Nozzle. A Feeder supplies a Part. Vision settings are assigned to Parts and Packages. Jobs and Boards are product files; Parts, Packages, Feeders and Vision belong to the machine configuration.](images/diagrams/dg01_en.png)

*Figure 2.1.* **The top row belongs to each product, the lower part belongs to the machine.** Jobs and Boards are files you open and save for each product. Parts, Packages, Feeders and Vision live in the machine configuration and are shared by every job. So changing the height of a part changes it for every job that uses that part.

## 2.1 Quick glossary

**Table 2.1.** OpenPnP terms

| Term | Meaning | Example |
|---|---|---|
| **Machine** | The whole pick-and-place machine: axes, head, cameras, feeders. Its configuration is stored in `machine.xml`. | — |
| **Head** | The assembly that moves in X and Y, carrying the nozzles and usually the top camera. | `H1` |
| **Nozzle** | The vacuum shaft on the head; it moves up and down (Z) and rotates (C). | `N1, N2` |
| **Nozzle tip** | The tip fitted on a nozzle that actually touches the component. Chosen by component size. Changed by hand on the AFARCO machine. | `1-N1-065, 5-N2-220` |
| **Top camera** | Mounted on the head, looking down (down-looking). Used to view the board, find fiducials and find tape holes on feeders. | `TOP` |
| **Bottom camera** | Fixed in place, looking up (up-looking). Photographs the part held on the nozzle tip to measure its offset and angle before placing. | `BOTTOM` |
| **Actuator** | A device that can be switched on and off: vacuum valve, light, feeder pusher… | `VC1, LED TOP` |
| **Part** | One specific kind of component, usually matching one part number. | `R0603-1K` |
| **Package** | The body and its physical dimensions. Many parts share one package. | `R0603, RES-SMD-0402` |
| **Footprint** | The shape and positions of the package’s pads. Vision uses it to check size and to recognise fiducials. | — |
| **Feeder** | Where components come from: tape, tray, tube, automatic feeder. Each feeder supplies one part. | `Feeder “4”` |
| **Board** | One circuit board and its placement list. | `.board.xml` |
| **Panel** | Several boards on one sheet, identical or different ([Chapter 9](https://afarco.com/docs/handbook/jobs-and-panels)). | `.panel.xml` |
| **Placement** | One location where a component is placed: reference designator, part, X, Y, rotation, board side. | `R1, C3, U2` |
| **Fiducial** | A round copper mark on the board that lets the machine determine the board’s exact position and angle. | `F1, F2` |
| **Job** | One production run: which boards or panels to populate and where they sit on the machine. | `.job.xml` |

## 2.2 Board, Job and the two kinds of saving

> [!TIP]
> **How a Board differs from a Job**
>
> The Boards tab holds the “drawing” of the board, the same for every production run. The Job tab holds “this production run”: where the board sits on the machine bed and how many components have been placed. One board can appear in many jobs, or several times in one job if you put several boards on the machine at once.

> [!IMPORTANT]
> **Two different kinds of saving**
>
> `File › Save Job` saves only the job file. Parts, Packages, Feeders and any edited board or panel files are saved with `File › Save Configuration`; for each edited board or panel file OpenPnP asks whether to save it, answer Yes. The machine configuration lives in the `.openpnp2` folder of the user account, on Windows `C:\Users\<name>\.openpnp2`.

## 2.3 The AFARCO PnP in OpenPnP

Every part of the AFARCO PnP has a name in OpenPnP. You will meet these names in the tool selector, the Actuators tab, the Feeders tab and the Packages tab.

![Head H1 has one Z motor driving a belt; N1 and N2 are attached to opposite sides of the belt, so when N1 goes down N2 goes up. N1 rotates with C1, N2 with C2. Camera TOP is mounted on the head, looking down at the board.](images/diagrams/dg02_en.png)

*Figure 2.2.* **N1 and N2 share one Z motor through a belt.** The Z motor drives a belt with one nozzle on each side. In the configuration, the Z axis of N1 is the inverse mapping of the Z axis of N2: as far as N1 goes down, N2 goes up, and vice versa. Each nozzle rotates with its own motor. Camera TOP is mounted on the head and travels with both nozzles.

**Table 2.2.** Names of the AFARCO machine components in OpenPnP

| Component | Name in OpenPnP | Notes |
|---|---|---|
| **Head** | `H1` | Carries the two nozzles and camera TOP. |
| **Two nozzles** | `N1, N2` | Share one Z motor through a belt: when N1 goes up, N2 goes down. Rotated separately by C1 and C2. |
| **Nozzle tips** | `1-N1-065, 2-N1-220, 3-N1-400 4-N2-065, 5-N2-220, 6-N2-400` | Samsung CP45 style, three sizes for each nozzle. Changed by hand (section [6.3](https://afarco.com/docs/handbook/parts-and-packages#s-6-3)). |
| **Top camera** | `TOP` | Looks down: finds fiducials, checks feeder pick locations. |
| **Bottom camera** | `BOTTOM` | Looks up, fixed: aligns parts before placing. |
| **Vacuum valves, pump** | `H1:VC1, H1:VC2, PUMP` | Vacuum valves on the head and the vacuum pump. |
| **Lights, fan** | `LED TOP, LED BOT, FAN` | Ring lights of the two cameras; fan. |
| **AF Feeder** | `Feeder “1” … “40”` | ReferenceAutoFeeder type, 20 front slots and 20 rear slots. Feed commands go through the AF FEEDER actuator (section [7.1](https://afarco.com/docs/handbook/feeders#s-7-1)). |
| **Controller board** | `GcodeAsyncDriver` | Smoothieboard-style board, connected to the computer by USB. |
| **Feeder bus** | `Driver AF FEEDER` | Separate USB–RS485 adapter for the AF Feeders. |

> [!IMPORTANT]
> **Do not delete**
>
> The `FIDUCIAL-HOME` part and package (note DO NOT DELETE) belong to the machine, not to any board. Do not delete them when cleaning up the Parts or Packages tab.
