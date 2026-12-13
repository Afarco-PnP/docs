# Part D — Parts, packages and nozzle

> This page mirrors the [AFARCO documentation](https://afarco.com/docs). The website has the latest version: [afarco.com/docs/first-job/parts-and-nozzle](https://afarco.com/docs/first-job/parts-and-nozzle)

> [!NOTE]
> **In this part**
>
> - [D1. Set the part heights](https://afarco.com/docs/first-job/parts-and-nozzle#d1)
> - [D2. Assign the N065 nozzle tip](https://afarco.com/docs/first-job/parts-and-nozzle#d2)
> - [D3. Use nozzle N1 only](https://afarco.com/docs/first-job/parts-and-nozzle#d3)
> - [D4. Calibrate the N065 nozzle tip](https://afarco.com/docs/first-job/parts-and-nozzle#d4)

## D1. Set the part heights

1. Open the **Parts** tab.
2. Type `RES-SMD-0` in the **Search** box.
3. Double-click the **Height** cell of `RES-SMD-0603-1K` and `RES-SMD-0805-1K` and enter **0.5** (mm). Press Enter after each value.

![OpenPnP screenshot: Parts height](images/s16-parts-height.png)

> [!NOTE]
>
> **Never leave a height at 0.000.** OpenPnP raises an error when it tries to pick the part. 0.5 mm is typical for these resistors; measure your parts with calipers for the best result.

## D2. Assign the N065 nozzle tip

1. Open the **Packages** tab.
2. Select the package **RES-SMD-0603**.
3. Open the **Nozzle Tips** tab at the bottom.
4. Tick **1-N1-065** only.

![OpenPnP screenshot: Pkg 0603](images/s17-pkg-0603.png)

1. Select **RES-SMD-0805** and tick **1-N1-065** in the same way.

![OpenPnP screenshot: Pkg 0805](images/s18-pkg-0805.png)

## D3. Use nozzle N1 only

Both packages are now allowed only on tip 1-N1-065, so the job picks every part with **N1**. Keep **N1 - 1-N1-065** selected in Machine Controls (picture [C1](https://afarco.com/docs/first-job/locate-board#c1), item 1) when you jog or test.

## D4. Calibrate the N065 nozzle tip

Nozzle tip calibration measures how far the N065 tip runs off centre when N1 rotates, and corrects every pick for it. Do it after fitting the tip and after homing.

![Machine Setup — nozzle tip 1-N1-065, Calibration tab, bottom camera view.](images/s31-nozzle-cal.jpg)

Machine Setup — nozzle tip 1-N1-065, Calibration tab, bottom camera view.

1. **Machine Setup** tab
2. **Nozzle Tips > ReferenceNozzleTip 1-N1-065**
3. **Calibration** tab
4. **Enable?** — ticked
5. Move nozzle to the bottom camera (red)
6. **Calibrate**
7. **Status** — result of the last calibration
8. Bottom camera view: the N065 tip, round and centred
9. Nozzle selector: **N1 - 1-N1-065**

1. Home the machine and select **N1 - 1-N1-065** in Machine Controls (9).
2. Open the **Machine Setup** tab (1), expand **Nozzle Tips** and select **ReferenceNozzleTip 1-N1-065** (2).
3. Open the **Calibration** tab (3) and tick **Enable?** (4).
4. Choose **Camera: BOTTOM** in the camera list above the camera view.
5. Click the red nozzle button (5). N1 moves over the bottom camera. The tip must look round, sharp and close to the crosshair (8).
6. Click **Calibrate** (6). N1 turns through 12 positions (Circle Divisions) while the bottom camera measures the tip.
7. Read the **Status** line (7): camera position offset, runout and RMS error. A small RMS error (for example 0.020 mm) means a good result.
8. Keep **Auto Recalibration = NozzleTipChangeInJob**, click **Apply** if it is active, then **File > Save Configuration**.

![Calibration panel (detail).](images/s31b-nozzle-cal-detail.png)

Calibration panel (detail).

> [!NOTE]
>
> If calibration fails, clean the tip, check the bottom camera light and focus, and make sure the tip is seated straight on N1. Then click **Calibrate** again.
