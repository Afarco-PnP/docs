# Part C — Connect the machine and locate the board

> This page mirrors the [AFARCO documentation](https://afarco.com/docs). The website has the latest version: [afarco.com/docs/first-job/locate-board](https://afarco.com/docs/first-job/locate-board)

> [!NOTE]
> **In this part**
>
> - [C1. Enable and home the machine](https://afarco.com/docs/first-job/locate-board#c1)
> - [C2. Check the nozzle-to-PCB height (Z ≈ −31 mm)](https://afarco.com/docs/first-job/locate-board#c2)
> - [C3. Set the board origin (X, Y)](https://afarco.com/docs/first-job/locate-board#c3)
> - [C4. Set up the fiducial points](https://afarco.com/docs/first-job/locate-board#c4)
> - [C5. Turn on and run the fiducial check](https://afarco.com/docs/first-job/locate-board#c5)
> - [C6. Verify the alignment](https://afarco.com/docs/first-job/locate-board#c6)

> [!WARNING]
> **Safety**
>
> before any move, make sure both nozzles are up, nothing loose lies on the bed, and you stand next to the machine with a hand near the stop button.

## C1. Enable and home the machine

![Machine Controls — Jog tab.](images/s25-jog.png)

Machine Controls — Jog tab.

1. Nozzle selector — choose **N1 - 1-N1-065**
2. Enable button — connects and powers the machine
3. Home — homes X, Y, Z and runs the visual (fiducial) homing
4. Z jog up / down for the selected nozzle; **P** = park (retract to safe Z)
5. Jog distance per click: 10, 1.0, 0.1 or 0.01 mm

1. Click the **Enable** button (2). It turns red when the machine is on.
2. Click **Home** (3) and wait until the machine stops.

## C2. Check the nozzle-to-PCB height (Z ≈ −31 mm)

On the AFARCO PnP the N1 tip touches the PCB surface at about **Z = −31 mm**. **This value can differ slightly from machine to machine because of mechanical assembly.** Check it on your machine before the first job:

1. Select **N1 - 1-N1-065** in the nozzle selector (1).
2. Jog the head so that N1 is above the Demoboard, on bare PCB (not on tape or a pad).
3. Set the jog distance (5) to **1.0** and press **Z down** (4) step by step to about Z = −29 mm. Watch the Z value on the DRO.
4. Set the jog distance to **0.1** and keep pressing **Z down** until the tip just touches the PCB surface, as in the photo.
5. Read the **Z** value on the DRO, bottom right of the window (for example −31.000).
6. Click **P** under Z to park the nozzle: it retracts straight up to safe height. Always do this before you move X or Y.

![N1 with the N065 tip lowered until it just touches the PCB surface (1).](images/p3-nozzle-pcb.jpg)

N1 with the N065 tip lowered until it just touches the PCB surface (1).

![DRO (Digital Read-Out). Read Z here when the tip touches the PCB.](images/s26-dro.png)

DRO (Digital Read-Out). Read Z here when the tip touches the PCB.

1. In the **Job** tab, double-click the **Z** cell of the board and type the value you read, for example `-31`, then press Enter.

![OpenPnP screenshot: Board z](images/s24-board-z.png)

## C3. Set the board origin (X, Y)

In OpenPnP, buttons with **red** in the icon **move** the camera or nozzle **to** a stored position. Buttons that are **blue only** **capture** (save) the current camera or nozzle position.

![Boards toolbar (Job tab).](images/s27-board-toolbar.png)

Boards toolbar (Job tab).

1. Start / Step the job
2. Move camera to the board location (red)
3. Move nozzle to the board location (red)
4. Capture camera location (blue)
5. Capture nozzle location (blue)
6. Fiducial Check

1. Jog the top camera until the crosshair is exactly on the **front-left corner** of the Demoboard (the CAD origin, just in front of fiducial 1).
2. Select the board in the Boards table and click **Capture camera location** (4, blue). The board X and Y are filled in.
3. To check, jog away and click **Move camera to the board location** (2, red): the crosshair must return to the board corner.

![Top camera on the board origin (front-left corner), with the DRO below.](images/cam-origin.jpg)

Top camera on the board origin (front-left corner), with the DRO below.

## C4. Set up the fiducial points

OpenPnP finds a fiducial by matching the top-camera image against a pattern made from the fiducial's package footprint. On the Demoboard each fiducial is a **1 mm round copper pad** in a 2 mm opening. The import created the part `FIDUCIAL-1X2-FIDUCIAL1X2` with the package `FIDUCIAL-1X2`. Set it up in five steps: footprint, vision setting, camera on a fiducial, pipeline, test.

Checklist of everything involved, with the Demoboard values:

| Item | Where | Demoboard value |
|---|---|---|
| Fiducial placements | Job > Placements | IDs 1–4, Type = Fiducial, Enabled |
| Part | Parts | FIDUCIAL-1X2-FIDUCIAL1X2, height 0 |
| Package footprint | Packages > FIDUCIAL-1X2 > Footprint | 1 pad, 1.0 × 1.0 mm, roundness 100 % |
| Vision setting | Vision > FiducialVision > FIDUCIAL-1X2 | Own setting (Specialize), Max. Distance 4 mm |
| Board | Job > Boards | Check Fids ticked |
| Test | Job > Boards toolbar | Fiducial Check button |

### C4.1 Draw the fiducial footprint

1. Open the **Packages** tab (1) and select **FIDUCIAL-1X2** (2).
2. Open the **Footprint** tab (3). If the Pads list is empty, click the green **+** (5) to add a pad.
3. Set the pad (4): Name `1`, X `0`, Y `0`, Width `1.0`, Length `1.0`, % Round `100`. A yellow circle of the same size appears in the camera view (6).

![OpenPnP screenshot: Fid footprint](images/s32-fid-footprint.jpg)

1. Packages tab
2. FIDUCIAL-1X2
3. Footprint tab
4. Pad: 1.0 × 1.0 mm, 100 % round
5. Add pad (+)
6. Footprint shown in the camera view

### C4.2 Give the fiducial its own vision setting

By default the package uses the shared **- Footprint Fiducial Vision Settings -**, which cannot be edited. Create a setting that belongs to this package only:

1. Still on **FIDUCIAL-1X2**, open the **Fiducial Vision Settings** tab (1).
2. Click **Specialize for FIDUCIAL-1X2** (2). OpenPnP creates a setting named **FIDUCIAL-1X2** (3), already **Enabled** (4). Its **Edit** button (5) is now active.

![OpenPnP screenshot: Fid specialize](images/s36-fid-specialize.png)

### C4.3 Put the top camera on a fiducial

1. In the **Job** tab, click fiducial placement **1** (1).
2. Click **Move camera to placement** (2, red). The yellow circle must sit on the copper fiducial (3). If it does not, check the pad size or set the board origin again ([C3](https://afarco.com/docs/first-job/locate-board#c3)).

![OpenPnP screenshot: Fid placement](images/s34-fid-placement.jpg)

### C4.4 Open and tune the fiducial pipeline

1. Open the **Vision** tab (1) and set **Type** to **FiducialVision** (2).
2. Select the **FIDUCIAL-1X2** setting whose **Assigned to** shows **FIDUCIAL-1X2** (3, 4).
3. Click **Edit** (5). The Pipeline Editor opens.

![OpenPnP screenshot: Vision tab](images/s37-vision-tab.jpg)

Click each stage in the list on the left and check its picture on the right:

- **template** — the search pattern built from the footprint: a white 1 mm circle. If it is not a clean circle of the right size, correct the footprint ([C4.1](https://afarco.com/docs/first-job/locate-board#c4-1)).

![OpenPnP screenshot: Pipe template](images/s39-pipe-template.jpg)

- **image** — the live top-camera picture. The fiducial must be clearly visible near the centre. If the picture is too dark or too bright, adjust the TOP camera exposure in **Machine Setup > Cameras**.

![OpenPnP screenshot: Pipe image](images/s40-pipe-image.jpg)

- **match_template** — compares the pattern with the picture. A single bright spot on the fiducial means a good match (3). **threshold** (2) is the minimum match score, 0.7 by default: if the fiducial is not found, lower it in small steps (for example 0.6); if OpenPnP locks onto the wrong spot, raise it.
- **draw_keypoints** — shows the found position marked on the picture. Check that the mark sits on the centre of the fiducial.

![match_template stage (illustration of a good match: one bright spot).](images/s38-pipe-match.jpg)

match_template stage (illustration of a good match: one bright spot).

1. Close the Pipeline Editor and click **Yes** to save the changes.
2. Choose **File > Save Configuration**.

### C4.5 Alternative: circular symmetry method

If template matching often misses the fiducial (shiny copper, uneven light), switch the FIDUCIAL-1X2 pipeline to the circular symmetry method. It looks for the most round, symmetric spot in the picture and is less sensitive to lighting. The diameter range is taken **automatically from the 1 mm footprint** ([C4.1](https://afarco.com/docs/first-job/locate-board#c4-1)), so you do not have to enter pixel sizes.

1. Open the file `AFARCO fiducial pipeline - circular symmetry.xml` supplied with this guide in Notepad, press Ctrl+A, then Ctrl+C.
2. Open the FIDUCIAL-1X2 pipeline as in [C4.4](https://afarco.com/docs/first-job/locate-board#c4-4) (Vision tab > FIDUCIAL-1X2 > Edit).
3. Click the **Paste** icon (1) in the Pipeline Editor toolbar and confirm. The stage list now shows **image**, **circular**, **results** and **draw**.
4. Click the **circular** stage (2) and check its settings (below).

![Pipeline Editor with a circular symmetry pipeline. Picture: top-camera view of fiducial 1; the yellow circle marks the detected fiducial (illustration).](images/s43-pipe-circular.jpg)

Pipeline Editor with a circular symmetry pipeline. Picture: top-camera view of fiducial 1; the yellow circle marks the detected fiducial (illustration).

1. Paste pipeline from clipboard.
2. circular stage (DetectCircularSymmetry): finds the fiducial.
3. minDiameter, maxDiameter, maxDistance are greyed out: OpenPnP fills them in from the footprint and the Max. Distance setting. Do not change them here.
4. minSymmetry: how round the spot must be. Start at 1.2.
5. heatMap: tick it while tuning to see the heat map.
6. Result line: Circle [x, y, diameter, score] when a fiducial is found.

| Setting | Start value | How to tune |
|---|---|---|
| Max. Distance (Vision tab slider) | 4 mm | How far from the expected position OpenPnP searches. Raise to 5–6 mm only if the board is placed far off; keep it small so holes and round pads nearby are ignored. |
| circular: minSymmetry | 1.2 | Lower in small steps (1.1, 1.0) if a good fiducial is not found. Raise (1.5) if OpenPnP picks a wrong spot. |
| circular: heatMap | on while tuning | The brightest yellow point must sit on the centre of the fiducial. |
| TOP camera exposure | — | The copper pad must be clearly lighter than the board around it, with no saturated white blob. |

Check on all 4 fiducials: the yellow circle of the **draw** stage must sit on the pad and the result line must show a diameter close to the pad size. Then close the editor, click **Yes**, and choose **File > Save Configuration**.

> [!NOTE]
>
> Use one method per package. Template matching ([C4.4](https://afarco.com/docs/first-job/locate-board#c4-4)) and circular symmetry ([C4.5](https://afarco.com/docs/first-job/locate-board#c4-5)) both work on the Demoboard; keep whichever passes Fiducial Check reliably.

### C4.6 Test with Fiducial Check

The pipeline editor alone does not prove the result. In the **Job** tab, select the board and click the **Fiducial Check** button (1): the yellow-green icon with the orange dot. Its tooltip reads “Perform a fiducial check for the board and update it's location and rotation.”

![Fiducial Check button (1) and its tooltip.](images/s41-fid-check.png)

Fiducial Check button (1) and its tooltip.

The camera visits the 4 fiducials one after another and OpenPnP updates the board X, Y and rotation. It must find all 4 without errors. If it fails, go back to [C4.4](https://afarco.com/docs/first-job/locate-board#c4-4) (or try [C4.5](https://afarco.com/docs/first-job/locate-board#c4-5)) and keep tuning.

If Fiducial Check fails:

| What you see | What to do |
|---|---|
| Fiducial not found | Check that the camera picture is sharp and the pad is clearly visible. Template: lower threshold to 0.6. Circular: lower minSymmetry to 1.1. |
| Wrong spot found (hole, round pad) | Reduce Max. Distance (for example 3 mm). Template: raise threshold. Circular: raise minSymmetry. |
| Dark spot or glare in the middle of the pad | The shiny copper reflects the light. Lower the TOP camera exposure or the light level until the pad looks evenly bright. |
| Error far from the expected position | The board origin ([C3](https://afarco.com/docs/first-job/locate-board#c3)) is off by more than Max. Distance. Set the origin again, then retry. |

### C4.7 Add fiducial points to your own boards

If your own placement file has no fiducials, add them by hand: in the Placements table click the green **+**, enter an ID such as `FID1`, choose the part `FIDUCIAL-1X2-FIDUCIAL1X2`, type the fiducial X and Y from your PCB design, and set **Type = Fiducial**. Add at least 3 fiducials, as far apart as possible. The Demoboard has 4.

## C5. Turn on and run the fiducial check

1. In the **Boards** table of the Job tab, tick both **Enabled?** and **Check Fids**. **If Check Fids is not ticked, the job does not check the fiducials when it runs.**
2. Make sure placements 1–4 are type **Fiducial** and **enabled** ([B3](https://afarco.com/docs/first-job/create-job#b3), [B4](https://afarco.com/docs/first-job/create-job#b4)).
3. To check now, select the board and click **Fiducial Check** (6 in the toolbar picture). The camera visits the 4 fiducials and OpenPnP corrects the board position and rotation.

![OpenPnP screenshot: Check fids](images/s22-check-fids.png)

1. Check Fids — ticked (Enabled? is the column to its left)

![Top camera on the 4 fiducials, laid out as on the board (4 and 3 at the back, 1 and 2 at the front).](images/cam-fid-grid.jpg)

Top camera on the 4 fiducials, laid out as on the board (4 and 3 at the back, 1 and 2 at the front).

## C6. Verify the alignment

1. In the Placements table, click placement **21** (0603). The placement tools light up only when a placement is selected.
2. Click **Move camera to placement** (2, red). The crosshair must sit in the centre of the footprint.
3. Repeat with a placement on the other rosette, for example **140** (0805).

![Placement 21 selected (1); Move camera to placement (2).](images/s28-placement-toolbar.png)

Placement 21 selected (1); Move camera to placement (2).

> [!TIP]
> **Good result**
>
> the red crosshair sits exactly in the middle between the two pads of the part, and the yellow circle covers the footprint (1, enlarged on the right).

![Top camera after Move camera to placement: crosshair centred on the footprint.](images/c6-result.jpg)

Top camera after Move camera to placement: crosshair centred on the footprint.

If the camera does not land on the pads, set the origin again ([C3](https://afarco.com/docs/first-job/locate-board#c3)) and repeat the fiducial check before you continue.
