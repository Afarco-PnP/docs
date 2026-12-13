# 6. Parts, Packages and nozzle tips

> This page mirrors the [AFARCO documentation](https://afarco.com/docs). The website has the latest version: [afarco.com/docs/handbook/parts-and-packages](https://afarco.com/docs/handbook/parts-and-packages)

> [!NOTE]
> **In this chapter**
>
> - Every part needs a **non-zero Height** and the right package.
> - Every package needs at least one ticked nozzle tip, and that tip must be **Loaded?** on N1 or N2.
> - The machine does not change tips by itself: fit them by hand, then tell OpenPnP in the Machine Setup tab.

A part answers the question *what is this component*. A package answers *what shape is it*. For example, 1 kΩ and 4.7 kΩ resistors in 0603 size are two different parts but share the package `R0603`. Settings that depend on shape (nozzle tips, footprint) go on the package. Settings specific to each kind (height, speed) go on the part.

![Parts tab on the AFARCO machine: four parts FIDUCIAL-1X2-FIDUCIAL1X2, FIDUCIAL-HOME, R0603-1K, RES-SMD-0402-1K with columns ID, Description, Height, Through-Board Depth, Package, Speed %, BottomVision, FiducialVision, Placements, Feeders; R0603-1K selected, with the sub-tabs Settings, Bottom Vision Settings, Fiducial Vision Settings below.](images/06-parts.png)

*Figure 6.1.* **Parts tab, one row per part.** Here `R0603-1K` is 0.5 mm high, uses package R0603, has 302 placements in the open boards and 2 feeders.

1. **Toolbar:** new part, delete, **Pick** (feed and test-pick the selected part from the first feeder that has it), copy the part to the clipboard, create a new part from the clipboard.
2. **Height:** component height (mm). Must not be 0.
3. **Package:** the part’s package. Change it here if the import assigned the wrong one.
4. **Placements, Feeders:** how many placements use this part in the open boards, and how many feeders supply it.
5. **Part sub-tabs:** Settings (feed and pick retry counts), Bottom Vision Settings, Fiducial Vision Settings.

## 6.1 Parts

**Table 6.1.** Part columns

| Column | Meaning |
|---|---|
| **ID** | Part name, created automatically on import. |
| **Description** | Free-form description to help people recognise it. |
| **Height** | Component height above the board surface (mm). The machine uses it to know how far to lower the nozzle when placing. **It must not be 0**: the placement will show the Part Height status and the job will not run. |
| **Through-Board Depth** | The portion below the board surface (through-hole leads, locating pins). OpenPnP adds it when calculating the safe height while carrying the part. Usually 0 for SMD parts. |
| **Package** | The part’s package. |
| **Speed %** | Travel speed while the nozzle carries this part. Reduce it for heavy or large parts so they do not fly off or shift on the tip. |
| **BottomVision · FiducialVision** | Part-specific vision settings. Leave empty to use the package’s or the default ones (section [8.1](https://afarco.com/docs/handbook/vision#s-8-1)). |
| **Placements · Feeders** | Read-only: number of placements using the part and number of feeders supplying it. |

> [!TIP]
> **Where to find the height**
>
> Look it up in the datasheet, usually labelled H or T. For reference: a 0603 resistor is about 0.45 mm, a 0603 ceramic capacitor about 0.8 mm, a SOIC-8 IC up to about 1.75 mm. Always check the datasheet of the exact part number you use.

## 6.2 Packages and their six sub-tabs

![Packages tab: list with FIDUCIAL-1X2, FIDUCIAL-2X2, FIDUCIAL-HOME, R0603, RES-SMD-0402; R0603 selected; the Nozzle Tips sub-tab lists six nozzle tips, with 1-N1-065 and 5-N2-220 ticked.](images/06b-packages.png)

*Figure 6.2.* **Packages tab, Nozzle Tips sub-tab.** A missing tick here is the most common reason a job stops with a “no compatible nozzle tip” error.

1. **Selected package:** R0603.
2. **Six sub-tabs:** Nozzle Tips, Settings, Footprint, Vision Compositing, Bottom Vision Settings, Fiducial Vision Settings.
3. **Compatibility tick column:** the nozzle tips allowed to pick this package. For R0603 these are `1-N1-065` and `5-N2-220`.

**Table 6.2.** The six Package sub-tabs

| Sub-tab | Used to |
|---|---|
| **Nozzle Tips** | Tick the nozzle tips that can pick this package, on both N1 and N2. |
| **Settings** | Other package options. |
| **Footprint** | Body size and pad list. Vision uses the footprint to check part size and to recognise fiducials. |
| **Vision Compositing** | For parts larger than the bottom camera’s field of view: the machine takes several shots and stitches them. Not needed for small parts. |
| **Bottom Vision Settings · Fiducial Vision Settings** | Vision settings shared by every part with this package. |

![Footprint sub-tab of package R0603: Units, Body Width and Body Length all 0; four Generate buttons; fields Outside dimension, Inside dimension, Pad count, Pad pitch, Pad Across, % Roundness; empty Pads table with columns Name, Mark, X, Y, Width, Length, Rot., % Round.](images/06c-footprint.png)

*Figure 6.3.* **The R0603 footprint on the machine is currently empty.** Parts are still picked and aligned by the default bottom vision settings, but to enable `Part size check` (section [8.2](https://afarco.com/docs/handbook/vision#s-8-2)) you need to enter Body Width and Body Length.

1. **Units, Body Width, Body Length:** component body size.
2. **Generate:** buttons that quickly build the pad table from a template using the parameters in item 3; the last button has the KiCad icon. Hover over each button to see its name.
3. **Generate parameters:** outside and inside dimensions, pad count, pad pitch, distance across the pad rows, roundness.
4. **Pads table:** each pad with position, size and angle. The Mark column flags pad 1.

## 6.3 Nozzle tips on the AFARCO machine

The machine uses Samsung CP45-style nozzle tips in three sizes: 065, 220 and 400. In OpenPnP each nozzle has its own set of tips, so each size appears twice: `1-N1-065`, `2-N1-220`, `3-N1-400` belong to N1; `4-N2-065`, `5-N2-220`, `6-N2-400` belong to N2. The machine does not change tips by itself: you fit them by hand, then tell OpenPnP.

**Table 6.3.** Choosing the nozzle tip size

| Size | Suggested for |
|---|---|
| **065** | Small parts: 0402, 0603, 0805, SMD LEDs, SOT-23. |
| **220** | Larger parts: 1206, 2512, SOT-223, SOIC, tantalum capacitors. The N140 tip covers a similar range. |
| **400** | Large ICs and heavy parts: QFP, PLCC, SMD connectors. |

The table above is only a starting point. The best size is the one that picks firmly without touching neighbouring parts, so test with Pick before running a job.

### 6.3.1 Telling OpenPnP which tip is fitted

![Machine Setup tree: Heads, ReferenceHead H1, Nozzles with ReferenceNozzle N1 and N2, Cameras with camera TOP, Actuators VC1, VC2, PUMP; below, the Nozzle Tips group with six tips.](images/06e-machine-setup.png)

*Figure 6.4.* **Machine Setup tab.** ① N1 and N2 are under Heads › H1 › Nozzles. ② The six tips are in the Nozzle Tips group. Tick `Expand` at the top to open the whole tree.

![Nozzle Tips sub-tab of nozzle N1: columns Nozzle Tip, Compatible? and Loaded?; the three N1 tips are ticked Compatible, only 1-N1-065 is ticked Loaded.](images/06d-nozzle-tips-n1.png)

*Figure 6.5.* **Nozzle N1, Nozzle Tips sub-tab.** ① `Compatible?`: which tips can be fitted on N1 (the three N1 tips). ② `Loaded?`: which tip is fitted on N1 right now (1-N1-065).

1. **Fit the tip**
   Fit the required nozzle tip on N1 or N2.
2. **Tell OpenPnP**
   In the `Machine Setup` tab, select `ReferenceNozzle N1` (or N2), sub-tab `Nozzle Tips`: tick the `Loaded?` column for the tip you just fitted (press `Apply` if it lights up). The tool selector in Machine Controls will show the new tip name in brackets.
3. **Assign to the package**
   In the Packages tab, select the package, sub-tab Nozzle Tips: tick the tips fitted on **both N1 and N2**, if both can pick this package.

> [!TIP]
> **Let both nozzles work**
>
> If a package only has tips of one nozzle ticked, only that nozzle can pick it and the machine loses the advantage of picking two parts per cycle. Package `R0603` currently has both `1-N1-065` and `5-N2-220` ticked, matching the two tips fitted: N1 picks with the 065 tip, N2 with the 220 tip.

> [!IMPORTANT]
> **A common mistake with new boards**
>
> After importing a new board, review the Packages tab. Every newly created package needs at least one ticked tip, and that tip must be marked Loaded? on N1 or N2.
