# Part B — Create the job in OpenPnP

> This page mirrors the [AFARCO documentation](https://afarco.com/docs). The website has the latest version: [afarco.com/docs/first-job/create-job](https://afarco.com/docs/first-job/create-job)

> [!NOTE]
> **In this part**
>
> - [B1. Create a new board](https://afarco.com/docs/first-job/create-job#b1)
> - [B2. Import the placement file](https://afarco.com/docs/first-job/create-job#b2)
> - [B3. Mark the 4 fiducials](https://afarco.com/docs/first-job/create-job#b3)
> - [B4. Disable the positions you will not place](https://afarco.com/docs/first-job/create-job#b4)
> - [B5. Let failed picks retry later (optional)](https://afarco.com/docs/first-job/create-job#b5)
> - [B6. Save the job](https://afarco.com/docs/first-job/create-job#b6)

![OpenPnP main window.](images/s01-overview.jpg)

OpenPnP main window.

1. Camera view
2. Machine Controls (jog, home, nozzle selection)
3. Tabs: Job, Parts, Packages, Feeders …
4. Boards in the job
5. Placements of the selected board
6. DRO: current X, Y, Z and C position

## B1. Create a new board

1. In the **Job** tab, click the green **+** above the Boards table.
2. Choose **New Board…**.

![OpenPnP screenshot: New board](images/s02-new-board.png)

1. In the file dialog, type a name, for example `AFARCO-DEMO-BOARD-V1.board.xml`, in a folder you will keep (we use `Documents\AFARCO Demoboard`).
2. Click **Save**. The board appears in the Boards table.

![OpenPnP screenshot: Save board](images/s03-save-board.png)

## B2. Import the placement file

1. With the board selected, open **File > Import Placements**.
2. Choose **Altium .csv**.

![OpenPnP screenshot: Import menu](images/s05-import-menu.png)

1. Click **Browse** and select `Pick Place for AFARCO-DEMO-BOARD-V1-TOP-LAYER.csv`.
2. Keep **Create Missing Parts** and **Update Existing Part Heights** ticked.
3. Click **Import**. If OpenPnP asks about existing placements, choose **Replace**.

![OpenPnP screenshot: Import dialog](images/s06-import-dialog.png)

The Placements table now lists all positions of the board. The status bar shows the count (163 rows, including the 4 fiducials). OpenPnP names each part from footprint and value, for example `RES-SMD-0603-1K` and `RES-SMD-0805-1K`.

![OpenPnP screenshot: Imported](images/s07-imported.png)

1. Placement count for the board

## B3. Mark the 4 fiducials

1. Click row **1**, then Shift-click row **4** to select the four fiducial rows.
2. Right-click and choose **Set Type**.
3. Choose **Fiducial**.

![OpenPnP screenshot: Fiducial type](images/s08-fiducial-type.png)

The Type column now shows **Fiducial** and the Status turns **Ready**.

![OpenPnP screenshot: Fiducials set](images/s09-fiducials-set.png)

## B4. Disable the positions you will not place

Only the 16 × 0603 and 16 × 0805 resistors stay enabled, plus the 4 fiducials. The quickest way is to disable everything, then enable what you need.

1. Click any placement row and press **Ctrl+A** to select all rows.
2. Right-click and choose **Set Enabled**.
3. Choose **Disabled**. All checkboxes in the first column are cleared.

![OpenPnP screenshot: Disable all](images/s10-disable-all.png)

1. Type `RES-SMD-0603` in the **Search** box. Only the 16 × 0603 rows are shown (designators 21–28 and 148–155).
2. Click one row and press **Ctrl+A** to select them all.
3. Right-click and choose **Set Enabled**.
4. Choose **Enabled**.

![OpenPnP screenshot: Enable 0603](images/s11-enable-0603.png)

1. Repeat with `RES-SMD-0805` in the Search box (designators 29–36 and 140–147).
2. Repeat with `FIDUCIAL` to enable the 4 fiducials again. **Disabled fiducials are skipped by the fiducial check.**
3. Clear the Search box. Click the first column header to sort the enabled rows to the top.

![OpenPnP screenshot: Enabled list](images/s12-enabled-list.png)

1. Enabled placements (ticked)
2. The 4 fiducials, still enabled
3. Status bar: **32** placements in the job

### B4.1 Test with one feeder only (optional)

To test only one size, enable only that size in [B4](https://afarco.com/docs/first-job/create-job#b4): search `RES-SMD-0603` **or** `RES-SMD-0805`, not both, and enable the 4 fiducials as usual. The job then places 16 parts. In [Part E](https://afarco.com/docs/first-job/af-feeders), set up only the matching feeder.

| Test | Placements to enable | Feeder to set up |
|---|---|---|
| 0603 only (16 parts) | 21–28, 148–155 + fiducials 1–4 | Feeder 1 (slot 1) |
| 0805 only (16 parts) | 29–36, 140–147 + fiducials 1–4 | Feeder 2 (slot 2) |
| Both (32 parts) | All of the above | Feeders 1 and 2 |

## B5. Let failed picks retry later (optional)

1. Select all 32 enabled resistor rows.
2. Right-click, choose **Set Error Handling**, then **Defer**. A failed pick is retried later instead of stopping the job.

![OpenPnP screenshot: Defer](images/s13-defer.png)

1. Set Error Handling
2. Defer
3. Error Handling column — changes to Defer

## B6. Save the job

Choose **File > Save Job As**, type `AFARCO-DEMO-BOARD-V1.job.xml` in the same folder and click **Save**. Click **Yes** if OpenPnP asks to save the board file too.

![OpenPnP screenshot: Save job](images/s14-save-job.png)
