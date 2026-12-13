# Part E — Set up the AF Feeders

> This page mirrors the [AFARCO documentation](https://afarco.com/docs). The website has the latest version: [afarco.com/docs/first-job/af-feeders](https://afarco.com/docs/first-job/af-feeders)

> [!NOTE]
> **In this part**
>
> - [E1. Feeder 1 = 0603](https://afarco.com/docs/first-job/af-feeders#e1)
> - [E2. Feeder 2 = 0805](https://afarco.com/docs/first-job/af-feeders#e2)
> - [E3. Teach the pick location of each feeder](https://afarco.com/docs/first-job/af-feeders#e3)
> - [E4. Test picking a part and bottom vision](https://afarco.com/docs/first-job/af-feeders#e4)

Each AF Feeder slot is a feeder in OpenPnP, named by its slot number. The **AF FEEDER** actuator value is the slot number, so feeder **1** drives slot 1 and feeder **2** drives slot 2.

If you test one size only, set up only feeder 1 (0603) or only feeder 2 (0805), and leave the other feeder disabled.

## E1. Feeder 1 = 0603

1. Open the **Feeders** tab.
2. Select feeder **1**.
3. Open the **Part** list.
4. Choose **RES-SMD-0603-1K**.

![OpenPnP screenshot: Feeder part](images/s19-feeder-part.png)

1. Click **Apply** (bottom right).
2. Tick the **Enabled** checkbox of feeder 1 in the table.

![OpenPnP screenshot: Feeder1](images/s20-feeder1.png)

1. Feeder 1 (AF Feeder slot 1)
2. Enabled
3. Part = RES-SMD-0603-1K
4. Pick location buttons (see [E3](https://afarco.com/docs/first-job/af-feeders#e3))
5. Actuator value = 1 (slot number)

## E2. Feeder 2 = 0805

Select feeder **2**, choose **RES-SMD-0805-1K**, click **Apply** and make sure it is **Enabled**. The actuator value is **2**.

![OpenPnP screenshot: Feeder2](images/s21-feeder2.png)

## E3. Teach the pick location of each feeder

![Pick Location buttons: red = move to, blue = capture.](images/s21b-pick-buttons.png)

Pick Location buttons: red = move to, blue = capture.

1. Move camera to the pick location (red)
2. Move nozzle to the pick location (red)
3. Capture camera location (blue)
4. Capture nozzle location — saves Z (blue)

1. Select the feeder and click **Test feed**. The AF Feeder should advance the tape by one part.
2. Click **Move camera to the pick location** (1). Jog until the crosshair is centred on the part in the pick pocket, then click **Capture camera location** (3).
3. Click **Move nozzle to the pick location** (2). Jog N1 down with distance 0.1 mm until the tip just touches the top of the part, then click **Capture nozzle location** (4). This saves the pick Z.
4. Click **P** under Z to retract the nozzle, click **Apply**, and repeat for the other feeder.
5. Choose **File > Save Configuration** so the feeder settings are kept.

> [!NOTE]
>
> Expect a pick Z of roughly −30 to −33 mm. These are reference values only: every machine differs slightly, so always teach the pick Z on your machine with the real tape. Too high and the nozzle misses, too low and it pushes into the tape.

## E4. Test picking a part and bottom vision

Before you run the job, pick one part of each size from the **Parts** tab and let the bottom camera check it with **Test Alignment**. This proves in one go that the feeder, the pick Z, the N065 tip and bottom vision all work. Do it for `RES-SMD-0603-1K` (feeder 1), then `RES-SMD-0805-1K` (feeder 2).

**Before you start:**

- [ ] The package has the nozzle tip **1-N1-065** ticked ([D2](https://afarco.com/docs/first-job/parts-and-nozzle#d2)).
- [ ] The part height is set in the **Parts** tab ([D1](https://afarco.com/docs/first-job/parts-and-nozzle#d1)).
- [ ] The machine is homed.
- [ ] The reel is loaded in the AF Feeder and the cover tape is fixed to the take-up, so the part in the pick window is uncovered.

### E4.1 Pick the part

1. Open the **Parts** tab and select `RES-SMD-0603-1K` (1).
2. Click **Pick** (2). Its tooltip reads “Perform a feed and pick of the selected part from the first available feeder.” The AF Feeder advances one part, N1 goes down to the pick Z, picks the part and lifts it.

![Parts tab: part selected (1), Pick (2).](images/s46-part-pick.jpg)

Parts tab: part selected (1), Pick (2).

![N1 with the N065 tip holding a part after Pick.](images/e4-nozzle-part.jpg)

N1 with the N065 tip holding a part after Pick.

Check by eye: the part must hang flat and centred on the tip.

### E4.2 Test the alignment with the bottom camera

1. With the part still on N1 and the part still selected (1), open the **Bottom Vision Settings** tab (2).
2. Check that **Enabled?** is ticked (3).
3. Tick **Center After Test** (5) and click **Test Alignment** (4). N1 carries the part over the bottom camera, OpenPnP measures its offset and rotation, and then centres the part over the camera.
4. Look at the camera view: the part outline must be found and the part must sit centred on the crosshair, square to it.

![Bottom Vision Settings: Enabled (3), Test Alignment (4), Center After Test (5).](images/s47-test-alignment.jpg)

Bottom Vision Settings: Enabled (3), Test Alignment (4), Center After Test (5).

### E4.3 Adjust Threshold and Min. Detail Size

After the test the part stays over the bottom camera. Use it to set the **Threshold**:

1. Drag the **Threshold** slider (1). While you drag, the camera shows the black-and-white image that bottom vision uses, with the value at the top left (Threshold = …).
2. If large bright areas are left around the part (nozzle holder, camera housing, reflections), move the slider to the right, to a higher value, until they disappear and **only the white shape of the part** remains. Do not go so high that the part itself breaks up.
3. Click **Apply**, then click **Test Alignment** (2) again with **Center After Test** (3) ticked.

![Left: threshold too low. Right: threshold correct, only the part is left.](images/e4-threshold-en.jpg)

Left: threshold too low. Right: threshold correct, only the part is left.

![Threshold slider (1), Test Alignment (2), Center After Test (3), Min. Detail Size (4).](images/e4-slider.jpg)

Threshold slider (1), Test Alignment (2), Center After Test (3), Min. Detail Size (4).

**Min. Detail Size** (4) sets the smallest bright spot, in mm², that bottom vision still counts as part of the component. Spots smaller than this (dust, small reflections, noise) are ignored before OpenPnP draws the rectangle around the part. The slider runs from 0 to 0.25 mm²; the default is 0.01 mm². While you drag it, the camera shows the outlines that are kept.

| What you see | What to do |
|---|---|
| Small specks around the part are outlined, the red rectangle is bigger than the part or tilted | Move **Min. Detail Size** to the right (larger) until the specks are no longer outlined. |
| Parts of the component (an end contact) are no longer outlined, the rectangle is too small or shifted | Move **Min. Detail Size** to the left (smaller). |

Set the **Threshold** first, then fine-tune **Min. Detail Size**. For 0603 and 0805 keep it well below the size of one end contact (about 0.2 mm²); the default 0.01 mm² usually works. Click **Apply** and run **Test Alignment** again after each change.

> [!TIP]
> **Good result**
>
> the line at the top (1) shows the part name and the measured offsets X, Y and rotation C. The crosshair turns with the part and the part sits in the centre (2).

![Test Alignment passed: part found, offsets measured, part centred.](images/e4-aligned.jpg)

Test Alignment passed: part found, offsets measured, part centred.

> [!NOTE]
>
> The threshold belongs to the bottom vision setting **- Default Machine Bottom Vision -**, which all parts using it share. To change it for one part only, click **Specialize for** that part first.

**Drop the test part:** in Machine Controls open the **Special** tab (1) and click **Discard** (2): N1 drops the part at the discard location. **Recycle** (3) cannot be used with the AF Feeder, so it stays greyed out.

![Machine Controls, Special tab: Head Safe Z, Discard (2) and the greyed-out Recycle (3).](images/s45-special-recycle.png)

Special tab: Discard (2) is active only while the nozzle holds a part. Recycle (3) is not supported by the AF Feeder.

Repeat with `RES-SMD-0805-1K` (feeder 2).

| Problem or message | What to do |
|---|---|
| Nozzle not compatible with package | Tick nozzle tip 1-N1-065 for the package ([D2](https://afarco.com/docs/first-job/parts-and-nozzle#d2)) and check the feeder's **Part** field. |
| Effective Safe Z / Safe Z error | Check the part height in the Parts tab ([D1](https://afarco.com/docs/first-job/parts-and-nozzle#d1)). |
| No part on the nozzle | In the Feeders tab, make the pick Z 0.1 mm lower (for example −30.000 → −30.100), click **Apply** and try again. Check the N065 tip. |
| Nozzle presses the tape down or the part jumps out | Make the pick Z 0.1 mm higher. |
| Part picked tilted or off centre | Pick X/Y is not on the pocket centre: teach the camera location again ([E3](https://afarco.com/docs/first-job/af-feeders#e3)). |
| Test Alignment does not find the part | Adjust the Threshold ([E4.3](https://afarco.com/docs/first-job/af-feeders#e4-3)). Check the bottom camera image is sharp and the footprint of the package in the **Packages** tab is correct. |
| Feeder does not advance | Click **Test feed**. Check the Feed actuator is AF FEEDER and its value is the slot number (1 or 2). |
