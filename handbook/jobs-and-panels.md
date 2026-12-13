# 9. Creating jobs: single PCB and panels

> This page mirrors the [AFARCO documentation](https://afarco.com/docs). The website has the latest version: [afarco.com/docs/handbook/jobs-and-panels](https://afarco.com/docs/handbook/jobs-and-panels)

> [!NOTE]
> **In this chapter**
>
> - A job tells the machine which boards to populate and where each one is: single PCB, identical panel or mixed panel.
> - Locate the board: capture X, Y with the camera, Z with the nozzle, then run **Fiducial check**.
> - Every placement must be **Ready** or **Disabled** before running.
> - After editing a board or panel, run `Save Configuration` and answer Yes.

A job tells the machine which boards to populate this time and where each board sits on the machine bed. Boards can be loaded in three ways:

- **Single PCB**: One board on the machine at a time. The job holds one board. To place several loose boards at once, add the board several times, each at its own position.
- **Panel of identical boards**: Several identical boards on one sheet, for example 2 × 2. You only locate the whole sheet; each board’s position follows from the panel.
- **Mixed panel**: Different boards on the same sheet, for example the power board and the control board of one product.

The three examples in this chapter were really built in OpenPnP on the AFARCO machine, without enabling the machine. The screenshots show these files:

**Table 9.1.** Example files in this chapter

| File | What it is |
|---|---|
| **`PCB-DEMO-0402.board.xml`** | Copy of the DEMO 0402 board (151 R0603-1K resistors, 11 fiducials), with its size set to 100 × 100 mm. |
| **`PCB-DEMO-1K.board.xml`** | Copy of the demmo 1k lk board, also 100 × 100 mm. |
| **`VI DU 1 - PCB DON.job.xml`** | Example 1: job with a single board. |
| **`PANEL-2x2-DEMO-0402.panel.xml`** | Example 2: 2 × 2 panel of one board. |
| **`VI DU 2 - PANEL 2x2.job.xml`** | Example 2: job containing the panel above, with one board skipped (X-out). |
| **`PANEL-GHEP-0402-1K.panel.xml`** | Example 3: mixed panel of two different boards. |

## 9.1 Job tab toolbars

![The fourteen buttons on the Boards toolbar of the Job tab, numbered 1 to 14.](images/09-job-toolbar.png)

*Figure 9.1.* **Buttons 1–3 are greyed out while the machine is off. The move and capture buttons (7–13) only work once the machine is enabled and homed.** The names in the legend are taken from the OpenPnP 2.6 tooltips (hover over a button to see them).

1. **Start:** start the job. While running, the button turns into Pause.
2. **Step:** run one step and stop.
3. **Stop:** stop the job.
4. **Job-wide error mode.** Bell: report errors immediately (Alert) for placements with Error Handling set to Default. Press to switch to Defer: skip errors and report them at the end of the job.
5. **Add** a board or panel, new or existing.
6. **Remove** the selected board/panel from the job (the file is not deleted).
7. **Move the camera** to the origin of the selected board/panel.
8. **Move the camera** to the origin of the next board.
9. **Move the nozzle** to the board origin.
10. **Capture X, Y, Rot.** of the board from the current camera position.
11. **Capture Z** of the board from the nozzle’s current Z.
12. **Locate using several placements:** aim the camera at a few components in turn to calculate the board position and angle.
13. **Fiducial check:** the camera finds the fiducials and corrects the board position and angle automatically.
14. **Job Viewer:** layout of the boards in the job.

![The eight buttons on the Placements toolbar, numbered 1 to 8.](images/09b-placement-toolbar.png)

*Figure 9.2.* The eight buttons on the Placements toolbar, numbered 1 to 8.

1. **Add** a placement to the board.
2. **Delete** the selected placement.
3. **Move the camera** to the selected placement.
4. **Move the camera** to the next placement.
5. **Move the nozzle** to the placement.
6. **Capture the placement location** from the camera position.
7. **Capture the placement location** from the nozzle position.
8. **Open the feeder** of the placement’s part, very handy when fixing Missing Feeder errors.

## 9.2 Example 1: a single-PCB job

1. **Create a new job**
   `File › New Job` (<kbd>Ctrl+N</kbd>). The window title changes to `Untitled.job.xml`.
2. **Add the board**
   In the Job tab, press `+` › `Existing Board…`. The dialog lists the known boards; select a row and press OK, or press `Browse` to find a `.board.xml` file. In the example, choose `PCB-DEMO-0402.board.xml`.
3. **Check the side and enable Check Fids?**
   The `Side` column is Top. Tick `Check Fids?` so the machine looks for the fiducials when the job starts.
4. **Locate the board on the machine**
   Capture the board’s X, Y, Z and angle as described in [Locating the board on the machine](https://afarco.com/docs/handbook/jobs-and-panels#s-9-3) (section [9.3](https://afarco.com/docs/handbook/jobs-and-panels#s-9-3)) below. In the example, X −437.693, Y −430.657, Z −32, Rot. 0.182 come from the machine’s real DEMO 0402 job.
5. **Check the Status column**
   Every placement must be Ready or Disabled. The status bar reads `Placements: 0 / 151 Total`: 151 components will be placed; fiducials are not counted.
6. **Save the job**
   `File › Save Job As…`, name it `VI DU 1 - PCB DON.job.xml`.

![Menu of the + button in the Job tab: New Board…, Existing Board…, New Panel…, Existing Panel…](images/09c-job-add.png)

*Figure 9.3.* **Step 2:** the `+` button of the Job tab can add a board or a panel.

![The Add existing board to job dialog lists two known board files, with OK, Browse and Cancel buttons.](images/09d-add-existing-board.png)

*Figure 9.4.* **Add existing board to job dialog.** ① list of known boards, ② Browse to find another file.

![Job tab of Example 1: board Brd1 PCB-DEMO-0402, size 100 × 100, Side Top, X -437.693, Y -430.657, Z -32, Rot 0.182, Enabled and Check Fids both ticked; the placement table has F1 to F11 of type Fiducial and R1 onwards of type Placement, with Status Ready or Disabled.](images/09e-job-pcb-don.png)

*Figure 9.5.* **Example 1 after saving.** The window title shows the job name; a \* before the name means there are unsaved changes.

1. **Board in the job:** Brd1 is the ID of this occurrence, Name is the board file.
2. **X, Y, Z, Rot.:** position of the board origin on the machine bed.
3. **Enabled?** whether this board is run; **Check Fids?** whether fiducials are checked.
4. **Type:** F1–F11 are Fiducial (shaded blue), R1 onwards are Placement.
5. **Status:** Ready (green) or Disabled (grey). Fiducials F3–F9 are disabled.
6. **Enabled** for each placement.

![Job Viewer window: a 100 mm square board around X -437, Y -430 on the machine bed, fiducials shown as red crosses, resistors laid out as letters and two spoke patterns; on the right, the Reticle, Board/Panel Locations, Board/Panel Origins, Fiducials and Placements checkboxes.](images/09f-job-viewer.png)

*Figure 9.6.* **Job Viewer (button 14).** Tick `Fiducials` and `Placements` to see every component; scroll to zoom, drag to pan. This is the fastest way to see whether a board is rotated or flipped to the wrong side.

## 9.3 Locating the board on the machine

This step needs the machine enabled and homed. For a panel, do exactly the same on the panel’s row: the panel origin is the bottom-left corner of the panel sheet.

1. **Secure the board**
   Place the board firmly and flat on the machine bed.
2. **Capture the X, Y origin**
   Select the board row in the table. Jog the camera (or <kbd>Shift</kbd> + click on the image) until the crosshair is on the board origin, i.e. the bottom-left corner. Press button 10: X and Y are filled in automatically.
3. **Capture Z**
   Select a nozzle and lower it slowly until the tip just touches the board surface, then press button 11. Raise the nozzle again (the Z P button). Remember that N1 and N2 move in opposite directions.
4. **Locate precisely**
   Press button 13 (Fiducial check): the camera finds each fiducial and corrects X, Y and Rot. automatically. For a board without fiducials use button 12: OpenPnP guides you right below the camera view to aim at a few placements in turn.
5. **Check by eye**
   Choose a few placements spread across the board and press button 3 on the Placements toolbar. The crosshair must sit in the middle of the footprint.

> [!TIP]
> **Board-surface Z on the AFARCO machine**
>
> On the AFARCO machine the Z height at which the tip touches the PCB surface is usually about `−31 mm`, varying slightly between machines because of mechanical assembly. Always capture the real Z with the nozzle as in step 3; do not copy the value from another machine.

> [!IMPORTANT]
> **Fiducial check needs a roughly correct origin**
>
> Fiducial check only looks for marks around their predicted positions. If the board origin is off by a few millimetres or more, the camera will not see the marks. Do step 2 carefully first.

## 9.4 Example 2: a 2 × 2 panel of one board

A panel is created in the `Panels` tab and then added to the job. Panel coordinates are also measured from the bottom-left corner of the sheet, seen from the top. Example: a 215 × 215 mm sheet with four 100 × 100 mm boards; the border and the gaps between boards are all 5 mm.

1. **Create the panel**
   In the Panels tab, press `+` › `Create New Panel…` and name it `PANEL-2x2-DEMO-0402.panel.xml`.
2. **Enter the sheet size**
   Double-click the panel’s Width and Length cells: 215 and 215.
3. **Add the first board**
   In the Children area, press `+` › `Add Existing Board…` and choose PCB-DEMO-0402. Set X = 5, Y = 5: the bottom-left corner of the board is 5 mm from the sheet corner.
4. **Replicate into an array**
   Select the board you just added and press the `Create an array of children` button. Enter Columns 2, Rows 2, Step 105 and 105 (100 mm board + 5 mm gap). The preview immediately shows four boards. OK.
5. **Panel fiducials**
   Press the `Use children's fiducials/placements for panel alignment` button, then `Auto Select`: OpenPnP picks the four fiducials at the four corners of the sheet. If the sheet has its own fiducials on the border, use the `+` button (Add a fiducial to this panel) and enter their coordinates.
6. **Check with the Panel Viewer**
   The eye button of the Children area. Choose `Viewing All Descendants` and tick Fiducials and Placements.
7. **Save the panel file**
   `File › Save Configuration`. OpenPnP asks whether to save the changes to the panel file: choose `Yes`.

![The + button of the Panels tab: Create New Panel… and Existing Panel.](images/09g-panel-new.png)

*Figure 9.7.* **Step 1:** the `+` button of the Panels tab.

![The + button of the Children area: Add New Board…, Add Existing Board…, Add New Panel…, Add Existing Panel…](images/09h-panel-add-board.png)

*Figure 9.8.* **Step 3:** a panel can hold boards, or even sub-panels.

![Panel Array Generator dialog: Array Type Rectangular, Count 2 columns 2 rows, Step 105 and 105; preview of four boards in a 215 mm sheet.](images/09i-panel-array.png)

*Figure 9.9.* **Panel Array Generator.** The two `Alternate rows have` lines are for staggered panels; leave them at the defaults for ordinary panels.

1. **Count and Step:** number of columns (X), number of rows (Y) and the distance between the origins of two neighbouring boards.
2. **Preview:** the sheet border is a solid line, the boards are dashed.
3. **Board/Panel Locations:** shows each board origin (red cross).

![Panels tab when finished: panel PANEL-2x2-DEMO-0402, size 215 × 215; the Children area has four boards Brd1[1,1], Brd1[1,2], Brd1[2,1], Brd1[2,2] at X 5 or 110, Y 5 or 110; the Alignment Fiducials/Placements area has four fiducials borrowed from the boards.](images/09j-panels-tab.png)

*Figure 9.10.* Panels tab when finished: panel PANEL-2x2-DEMO-0402, size 215 × 215; the Children area has four boards Brd1[1,1], Brd1[1,2], Brd1[2,1], Brd1[2,2] at X 5 or 110, Y 5 or 110; the Alignment Fiducials/Placements area has four fiducials borrowed from the boards.

1. **Panel toolbar:** add, remove, copy panels, clean out unused panels.
2. **Selected panel.**
3. **Width, Length** of the sheet.
4. **Add/remove children** (boards or panels).
5. **Create an array of children** from the selected child.
6. **Panel Viewer.**
7. **Children:** IDs of the form `Brd1[row,column]`, X, Y position in the sheet, Enabled? and Check Fids? for each board.
8. **Add fiducials** to the panel, or borrow fiducials from the child boards.
9. **Alignment Fiducials/Placements:** the points the machine uses to locate the whole sheet.

![Dialog for choosing child-board fiducials to align the panel: options Show Hull Only, Fiducials, Placements, Both and the Auto Select button; four rows highlighted: Brd1[1,2] F2, Brd1[1,1] F1, Brd1[2,1] F11, Brd1[2,2] F10.](images/09k-panel-fid.png)

*Figure 9.11.* **Step 5.** ① `Hull Only` only shows the outermost marks. ② `Auto Select` picks a good set of marks. ③ The four selected marks are at the four corners of the sheet.

![Panel Viewer of the 2 × 2 panel: four identical boards in a 215 mm sheet, with all fiducials and placements.](images/09l-panel-viewer.png)

*Figure 9.12.* **Step 6: Panel Viewer.** Four identical boards, all facing the same way.

![Prompt Save PANEL-2x2-DEMO-0402.panel.xml? Do you want to save your changes… with Yes, No and Cancel buttons.](images/09n-save-panel.png)

*Figure 9.13.* **Step 7.** The panel and board files are only written to disk when you answer `Yes` in this prompt. `Save Job` does not write them.

### 9.4.1 Adding the panel to a job and skipping a bad board

1. **Add the panel to the job**
   `File › New Job`, then Job tab › `+` › `Existing Panel…`, and choose the panel you just created.
2. **Locate the panel**
   Proceed as in [Locating the board on the machine](https://afarco.com/docs/handbook/jobs-and-panels#s-9-3) (section [9.3](https://afarco.com/docs/handbook/jobs-and-panels#s-9-3)), but on the `Pnl1` row, aiming at the bottom-left corner of the sheet. The positions of the four child boards are calculated from the panel. In the example the panel is at X −450, Y −460, Z −32.
3. **Choose how fiducials are checked**
   Tick `Check Fids?` on the panel row so the machine locates the whole sheet using the four selected marks. Also tick it on individual boards if you want the machine to check each board, which is more accurate but slower.
4. **Skip a bad board (X-out)**
   Untick `Enabled?` for that board in the job, in the example Brd1[2,2]. The placement total drops from 604 to `453 Total` (3 boards × 151). This change is stored only in the job; the panel file is unchanged.
5. **Save the job**
   `File › Save Job As…` › `VI DU 2 - PANEL 2x2.job.xml`.

![Board table of example job 2: panel row Pnl1 215 × 215 at X -450, Y -460, Z -32, Check Fids ticked; four indented child board rows with calculated positions; Brd1[2,2] has Enabled unticked.](images/09m-job-panel.png)

*Figure 9.14.* Board table of example job 2: panel row Pnl1 215 × 215 at X -450, Y -460, Z -32, Check Fids ticked; four indented child board rows with calculated positions; Brd1[2,2] has Enabled unticked.

1. **Panel row** with the grid icon.
2. **Child boards** indented below; X and Y are machine coordinates already calculated.
3. **X-out:** Brd1[2,2] is disabled.
4. **Check Fids?** on the panel row.

## 9.5 Example 3: a mixed panel of two different boards

Same procedure as Example 2, except that each board is added by hand instead of generating an array.

1. **Create the panel**
   Panels tab › `+` › `Create New Panel…` › `PANEL-GHEP-0402-1K.panel.xml`, size 215 × 110.
2. **Add the first board**
   Children › `+` › `Add Existing Board…` › PCB-DEMO-0402, set X 5, Y 5.
3. **Add the second board**
   Repeat, press Browse to choose PCB-DEMO-1K, set X 110, Y 5.
4. **Fiducials, check and save**
   Auto Select the panel fiducials, check the Panel Viewer, then Save Configuration › Yes.

![Children area of the mixed panel: Brd1 is PCB-DEMO-0402 at X 5, Y 5; Brd2 is PCB-DEMO-1K at X 110, Y 5; both 100 × 100 mm.](images/09o-panel-ghep-children.png)

*Figure 9.15.* **Two different boards in one panel.** Each board has its own ID (Brd1, Brd2) and points to its own board file.

![Panel Viewer of the mixed panel: on the left the DEMO 0402 board, on the right the DEMO 1K board with a different component layout, both in a 215 × 110 mm sheet.](images/09p-panel-ghep-viewer.png)

*Figure 9.16.* **The mixed panel in the Panel Viewer.** The left and right boards have different component layouts and run in the same job.

> [!TIP]
> **Bottom-side or rotated boards in a panel**
>
> Each child board has its own `Side` and `Rot.` columns. The sample panel `pnp-test.panel.xml` in the folder `C:\Program Files\openpnp\samples\pnp-test` has one board on the bottom side rotated −90°; open it to see how this is declared.

## 9.6 Checking placement statuses

**Table 9.2.** Placement statuses and how to fix them

| Status | Meaning | How to fix |
|---|---|---|
| **Ready** | Ready. | — |
| **Missing Part** | The placement has no part assigned. | Assign a part in the Part column (Boards tab). |
| **Missing Feeder** | The part has no enabled feeder. | Enable or assign a feeder for the part (section [7.5](https://afarco.com/docs/handbook/feeders#s-7-5)). Button 8 on the Placements toolbar takes you straight to that feeder. |
| **Part Height** | The part height is 0. | Enter the Height in the Parts tab (section [6.1](https://afarco.com/docs/handbook/parts-and-packages#s-6-1)). |
| **Disabled** | The placement is disabled and will not be placed. | Normal for do-not-populate parts. |

![Left: right-click menu of the placement table in the Job tab with Set Type, Set Side (greyed out), Set Placed, Set Enabled, Set Error Handling. Right: right-click menu of the board table with Set Side, Set Enabled, Set Check Fids.](images/09r-chuot-phai.png)

*Figure 9.17.* **Right-click for bulk edits.** Left: placement table. Right: board/panel table.

> [!TIP]
> **Linked tables**
>
> With `View › Selections in Tables › Linked` (the machine is set to Linked), selecting a placement in the Job tab also selects the matching part and feeder in the other tabs.

## 9.7 Saving everything properly

**Table 9.3.** The two save commands

| Command | What it saves |
|---|---|
| **File › Save Job (<kbd>Ctrl+S</kbd>)** | Only the `.job.xml` file: which boards/panels, where they are, which boards are disabled, which placements are done. |
| **File › Save Configuration** | The machine configuration (machine, parts, packages, vision), and it asks about each edited `.board.xml` and `.panel.xml` file in turn: answer Yes to write them. |

> [!IMPORTANT]
> **A good habit**
>
> After editing a board or panel (size, placements, fiducials), always run `File › Save Configuration` and choose Yes. If you only Save Job, those edits stay in memory and can be lost if the computer shuts down unexpectedly.
