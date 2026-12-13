# 8. Vision: letting the cameras handle precision

> This page mirrors the [AFARCO documentation](https://afarco.com/docs). The website has the latest version: [afarco.com/docs/handbook/vision](https://afarco.com/docs/handbook/vision)

> [!NOTE]
> **In this chapter**
>
> - **Fiducial Vision** (top camera) finds the board; **Bottom Vision** (bottom camera) aligns the parts.
> - OpenPnP looks up settings in the order Part → Package → default.
> - Lighting decides most of the recognition quality; test with `Test Alignment`.

OpenPnP uses the cameras in two places, for two different purposes:

- **Fiducial Vision · top camera**: Finds the fiducial marks on the board to learn exactly where the board is and how far it is rotated. Runs when you press Fiducial Check, or when the job starts if the board has Check Fids? ticked.
- **Bottom Vision · bottom camera**: After picking, the nozzle carries the part over the bottom camera. OpenPnP measures how far the part is off-centre and rotated relative to the tip, and compensates when placing.

## 8.1 The order in which vision settings are looked up

![Vision settings lookup order: OpenPnP checks the Part first; if empty, the Package; if still empty, it uses the machine default.](images/diagrams/dg06_en.png)

*Figure 8.1.* **OpenPnP asks the part first, then the package, and only then uses the machine default.** Empty on the part means use the package’s; empty on the package means use the default. So only create specific settings when a component type really needs them.

## 8.2 Vision tab

![Vision tab with Type BottomVision: four settings sets, with Default Machine Bottom Vision selected and assigned to Bottom Vision; below are Assigned to, Manage Settings with Specialize, Generalize, Reset to Default, Enabled?, Pre-rotate, Rotation, Part size check, Size tolerance and Pipeline Edit, Reset.](images/08-vision.png)

*Figure 8.2.* **Vision tab on the AFARCO machine.** The configuration section continues below: recognition sliders and the Test Alignment section.

1. **Type:** choose whether to view the `BottomVision` settings (part alignment) or the `FiducialVision` settings (fiducial finding).
2. **List of settings sets**; the `Assigned To` column shows what each set is assigned to. The selected set is the machine default.
3. **Manage Settings:** Specialize creates a copy specific to the part/package, Generalize merges back to the shared settings, Reset to Default restores the original values.
4. **Enabled?, Pre-rotate, Rotation, Part size check, Size tolerance (%):** the main bottom vision fields (table below).
5. **Pipeline:** Edit opens the image processing chain, Reset restores the default. Beginners do not need to edit it.

**Table 8.1.** Main Bottom Vision Settings fields

| Field / button | What it does |
|---|---|
| **Enabled?** | Turns bottom vision on or off for the parts using this set. |
| **Pre-rotate** | Rotates the part to its placement angle before the shot, for a more accurate result. `Default` follows the machine-wide setting (pre-rotate is on for the AFARCO machine). |
| **Rotation** | How the angle is corrected after measuring. Leave it at `Adjust` as it is now. |
| **Part size check · Size tolerance (%)** | Compares the measured size with the footprint (Body Width, Body Length in section [6.2](https://afarco.com/docs/handbook/parts-and-packages#s-6-2)) to detect tilted picks, two parts stuck together or the wrong part. Currently `Disabled`. |
| **Sliders** | For example `Min. Detail Size`; scroll down to see them. Adjust when the recognition frame does not fit the part body properly. |
| **Test Alignment** | With a part on the nozzle, press it to take a test shot. `Placement Angle` is the assumed placement angle; `Center After Test` brings the part back to the camera centre after the test. |

![Lower part of Bottom Vision Settings: Min. Detail Size slider, Test Alignment section with the Placement Angle field, Test Alignment button, Center After Test box ticked, and the Vision Offsets section.](images/08b-test-alignment.png)

*Figure 8.3.* **Scroll to the end of the configuration section** to see ① the Test Alignment section.

## 8.3 Built-in settings sets

The AFARCO machine comes with the settings sets below. When a part is recognised poorly with the default set, try assigning a different set to its package before adjusting any parameters.

**Table 8.2.** Built-in vision settings sets

| Settings set | Used for |
|---|---|
| **`- Default Machine Bottom Vision -`** | Default for every part without specific settings. |
| **`- Stock Bottom Vision Settings -`** | OpenPnP’s original set: finds the rectangle enclosing the part. |
| **`- Rectlinear Symmetry Bottom Vision Settings -`** | Recognition based on the symmetry of leads and pads. |
| **`- Whole Part Body Bottom Vision Settings -`** | Recognition based on the whole part body. |
| **`Fiducial sets`** | Choose Type = FiducialVision to see them, for example the `- Footprint Fiducial Vision Settings -` set assigned to package FIDUCIAL-2X2. |

## 8.4 Testing bottom vision for a part

1. **Pick up the part**
   In the Feeders tab, select the feeder of that part and press `Pick`.
2. **Take a test shot**
   Open the Bottom Vision set the part uses (Vision tab, or the Bottom Vision Settings sub-tab of the part/package), scroll down and press `Test Alignment`.
3. **Check the result**
   Look at the BOTTOM camera image: the recognition frame must fit tightly around the part body.
4. **Adjust if wrong**
   If the frame is off or the machine reports nothing found, adjust sliders such as `Min. Detail Size` and try again. The preview updates as soon as you drag.
5. **Drop the part**
   When finished, `Discard` in the Special tab.

> [!TIP]
> **Lighting matters more than any parameter**
>
> Turn off the camera’s auto exposure, then adjust it so the brightest area of the image is not blown out. Many recognition errors disappear after this step. The ring lights of the two cameras are the LED TOP and LED BOT actuators in the Actuators tab: check the lights are on before adjusting parameters.

## 8.5 Fiducial vision and the pipeline

For fiducials, the fiducial’s package needs a footprint of one round pad exactly the diameter of the mark on the board (usually 1 mm). If Fiducial Check fails, move the camera to each fiducial (red camera button on the placement toolbar) to see whether the mark is inside the frame, then check the lighting.

Every vision settings set has a *pipeline*: a chain of image processing steps such as blurring, colour filtering, thresholding, contour finding and finding the enclosing rectangle. Beginners do not need to edit the pipeline. The sliders in the settings set already expose the parameters that most often need adjusting.
