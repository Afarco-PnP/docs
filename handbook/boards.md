# 5. Boards: bringing PCB data into OpenPnP

> This page mirrors the [AFARCO documentation](https://afarco.com/docs). The website has the latest version: [afarco.com/docs/handbook/boards](https://afarco.com/docs/handbook/boards)

> [!NOTE]
> **In this chapter**
>
> - Put the origin at the **bottom-left corner** of the board before exporting the position file.
> - Create the board, import the file, tick `Create Missing Parts`, then save with `Save Configuration`.
> - Review every column of the placement table; fiducials must have Type `Fiducial`.

A board is the drawing of one product: how wide and long it is and where each component sits. You create the board only once per product, then reuse it in as many jobs and panels as you like.

![Boards tab: a list of four boards, DEMO 0402, demmo 1k lk, PCB-DEMO-0402 and PCB-DEMO-1K, with Width and Length columns; below it, the placement table of PCB-DEMO-0402 with fiducials F1 to F4.](images/05-boards.png)

*Figure 5.1.* **The Boards tab holds the drawing of the board,** the same for every production run. The board’s position on the machine lives in the Job tab.

1. **Board toolbar:** add (Create New Board… or Existing Board), remove from the list, copy a board, and the broom button to clean out boards no job uses any more.
2. **Board list** with the `Width` and `Length` sizes. The two example boards have been set to 100 × 100 mm.
3. **Import placements from CAD files:** import a component position file into the selected board.
4. **View the layout** of the selected board.
5. **Placement table** of the board: Enabled, ID, Part, Side, X, Y, Rot., Type, Error Handling, Rank, Comments.

## 5.1 Exporting the position file from PCB software

This file goes by several names: centroid, pick-and-place or position file. Each line is one component, with reference designator, value, footprint, X, Y, rotation and top or bottom side.

**Table 5.1.** Exporting the position file by PCB software

| Software | How to export | Choose when importing into OpenPnP |
|---|---|---|
| **KiCad** | `File › Fabrication Outputs › Component Placement`. Format ASCII, Units Millimeters, one file per side. | `KiCAD .pos` |
| **Altium** | Export the Pick and Place file as CSV. | `Altium .csv` |
| **DipTrace** | Export Pick and Place as CSV. | `Diptrace .csv` |
| **EAGLE** | Use the `.brd` file directly, or run `mountsmd.ulp`. | `CadSoft EAGLE Board` or `EAGLE mountsmd.ulp` |
| **Proteus** | Export a `.pkp` file. | `Labcenter Proteus .pkp` |
| **Other software** | CSV with a header row and columns such as Designator, X, Y, Rotation, Layer. | `Reference CSV` |

> [!IMPORTANT]
> **Set the origin before exporting**
>
> OpenPnP measures component positions from the origin in the file. Put the origin at the bottom-left corner of the board. In KiCad: place the Drill/Place File Origin at the bottom-left corner and tick Use drill/place file origin when exporting. In section [9.3](https://afarco.com/docs/handbook/jobs-and-panels#s-9-3), this is exactly the point you aim the camera at.

![Board coordinates: origin (0,0) at the bottom-left corner, X increasing to the right, Y increasing upward. Component R1 sits at X 55 mm, Y 30 mm, rotated 90 degrees. Three fiducials near the corners.](images/diagrams/dg03_en.png)

*Figure 5.2.* **Every placement coordinate is measured from the board origin.** Looking at the board from the top, X increases to the right and Y upward, even for components on the bottom side. Fiducials should be far apart, near the corners. Two marks are enough to find position and angle; with three, the machine can also compensate for board stretch.

## 5.2 Creating a board and importing placements

1. **Create a new board**
   In the `Boards` tab, press `+` › `Create New Board…` and name the file, for example `PCB-DEMO-0402.board.xml`. Keep the board file in the same folder as the product’s PCB files.
2. **Enter the size**
   Double-click the board’s `Width` and `Length` cells, type the size (mm), press Enter. The size is needed for panels (to lay out boards) and for bottom-side components.
3. **Open the import dialog**
   Select the new board, press the `Import placements from CAD files` button (red arrow on the Placements toolbar) or `File › Import Placements`, then choose the format.
4. **Choose files and options**
   Choose the top-side file, and the bottom-side file if there is one. Keep `Assign Parts` and also tick `Create Missing Parts` so OpenPnP creates any missing parts and packages.
5. **Import and save**
   Press `Import`. The placement list appears in the table below. Save the board with `File › Save Configuration` and answer `Yes` when asked to save the board file.

![Menu of the + button in the Boards tab: Create New Board… and Existing Board.](images/05b-board-add.png)

*Figure 5.3.* **Step 1:** the `+` button in the Boards tab.

![Import menu: Altium .csv, Diptrace .csv, CadSoft EAGLE Board, EAGLE mountsmd.ulp, KiCAD .pos, Labcenter Proteus .pkp, Reference CSV.](images/05c-import-menu.png)

*Figure 5.4.* **Step 3:** the seven import formats in OpenPnP 2.6.

![Import KiCAD .pos Files dialog: Top File and Bottom File fields with Browse buttons; Options with Assign Parts (ticked), Create Missing Parts, Use only Value as PartId; Cancel and Import buttons.](images/05d-kicad.png)

*Figure 5.5.* **Step 4:** ① top/bottom files, ② options, ③ Import. `Use only Value as PartId` names parts by value only (for example `10k`); usually leave it unticked.

> [!TIP]
> **How parts are named**
>
> On import, OpenPnP usually names a part by joining the footprint and the value from the PCB file, for example `R0603-1K`, and creates a package named after the footprint. Components with the same footprint and value share one part, so a single feeder serves them all.

## 5.3 Reviewing the placement table

Beginners skip this step more than any other, yet most errors during a job start here. Go through every column:

**Table 5.2.** Placement table columns

| Column | Meaning | What to do |
|---|---|---|
| **Enabled** | Whether this component is placed. | Untick do-not-populate (DNP) parts, through-hole parts and connectors to be hand-soldered. |
| **ID** | Reference designator on the board: R1, C3, U2, F1… | — |
| **Part** | Part assigned to the placement. | Check for duplicate names or wrong values. |
| **Side** | `Top` or `Bottom`. | Check it is the side you will run. |
| **X, Y, Rot.** | Coordinates and rotation, measured from the board origin. | Do not edit by hand unless the source file is wrong. |
| **Type** | `Placement` places a component, `Fiducial` is a fiducial mark (shaded blue). | Change fiducial marks to Fiducial. |
| **Error Handling** | `Default` follows the job setting; `Alert` stops and waits for the operator; `Defer` skips it and reports at the end of the job. | Leave Default at first. |
| **Rank** | Priority order (new in 2.6). 0 lets OpenPnP decide; use it when component A must be placed before component B. | Leave 0. |
| **Comments** | Free-form notes. | — |

> [!TIP]
> **Bulk editing**
>
> Select several rows (hold <kbd>Shift</kbd> or <kbd>Ctrl</kbd>), right-click and choose `Set Type`, `Set Side`, `Set Enabled` or `Set Error Handling`. In the Job tab the right-click menu also has `Set Placed`; if Set Type or Set Side are greyed out there, edit them in the Boards tab.

> [!IMPORTANT]
> **Fiducials need a part too**
>
> Each fiducial needs a part whose package has a footprint of one round pad exactly the diameter of the mark on the board. The AFARCO configuration already has the part `FIDUCIAL-1X2-FIDUCIAL1X2` (package FIDUCIAL-1X2) for 1 mm marks; for 2 mm marks, create a new part using package `FIDUCIAL-2X2`. If a fiducial is left with Type Placement, the machine will try to pick a component and place it on that mark.
