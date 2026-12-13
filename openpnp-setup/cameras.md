# Set Up the Cameras

> This page mirrors the [AFARCO documentation](https://afarco.com/docs). The website has the latest version: [afarco.com/docs/openpnp-setup/cameras](https://afarco.com/docs/openpnp-setup/cameras)

The AFARCO PnP has two cameras. As with the serial ports, the camera device must be selected on each new computer.

- **TOP camera** — mounted on the head and looking down at the PCB and feeders. In OpenPnP: **Heads → ReferenceHead H1 → Cameras → OpenPnpCaptureCamera TOP**.
- **BOTTOM camera** — fixed to the machine and looking up at parts held on the nozzles. In OpenPnP: **Cameras → OpenPnpCaptureCamera BOTTOM**.

## 10.1 Select the Camera Devices

Both cameras report the same name (**USB camera**), so OpenPnP cannot tell them apart by name. Connect them one at a time to find out which list entry belongs to which camera.

The TOP camera item is inside the head branch of the Machine Setup tree. Click the **+** boxes to open each level, or tick **Expand** to open the whole tree.

![Where the two cameras are found in Machine Setup: path to the TOP camera (1–5) and the BOTTOM camera](images/fig_cam_top_path.png)

*Figure 18.* Where the two cameras are found in Machine Setup: path to the TOP camera (1–5) and the BOTTOM camera

1. Close OpenPnP. Connect **only** the USB cable labeled **TOP Camera**.
2. Start OpenPnP and select **OpenPnpCaptureCamera TOP**, then open the **Device Settings** tab.
3. Under **Device**, select the **USB camera** entry. Under **Format**, select **1280 x 720, 30 FPS, MJPG**. Click **Apply** and check that the image appears. Note the position of this entry in the list.
4. Close OpenPnP. Connect the USB cable labeled **BOTTOM Camera** and start OpenPnP again.
5. Select **OpenPnpCaptureCamera BOTTOM → Device Settings**. Select the **other** USB camera entry (not the one used by the TOP camera), set **Format** to **1280 x 720, 30 FPS, MJPG**, and click **Apply**.

![Device Settings: (1) camera, (2) Device Settings tab, (3) Device and Format, (4) Properties, (5) Apply](images/fig_cam_device.png)

*Figure 19.* Device Settings: (1) camera, (2) Device Settings tab, (3) Device and Format, (4) Properties, (5) Apply

> [!IMPORTANT]
>
> If both cameras are set to the same device entry, one of them shows no image (a red X in the camera view).
>
> On a laptop, the built-in webcam also appears in the list (for example, **USB2.0 HD UVC WebCam**). Do not select it.

## 10.2 Camera Image Settings

Enter these values while each camera looks at its real target, so you can see the effect at once: the TOP camera at the AFARCO PnP Demo board (Section [10.3](https://afarco.com/docs/openpnp-setup/cameras#s-10-3)) and the BOTTOM camera at a nozzle tip (Section [10.4](https://afarco.com/docs/openpnp-setup/cameras#s-10-4)). In **Device Settings → Properties**, clear every **Auto** box and enter the values below, then click **Apply**. The same values are shown in the supplied reference images **Setting Camera Down.png** (TOP) and **Setting Camera UP.png** (BOTTOM).

| Property | Ubuntu TOP | Ubuntu BOTTOM | Windows TOP | Windows BOTTOM |
| --- | --- | --- | --- | --- |
| Brightness | -30 | -42 | 0 | 8 |
| Backlight Compensation | 0 | 0 | 0 | 0 |
| Contrast | 55 | 51 | 55 | 53 |
| Exposure | 112 | 100 | -9 | -9 |
| Focus | 176 | 176 | 176 | 176 |
| Gain | 0 | 0 | 0 | 0 |
| Gamma | 100 | 100 | 100 | 154 |
| Hue | 6 | 10 | 6 | 0 |
| Power Line Frequency | 1 | 1 | 1 | 1 |
| Saturation | 33 | 0 | 48 | 0 |
| Sharpness | 87 | 87 | 87 | 66 |
| White Balance | 3560 | 3560 | 4690 | 2860 |

> [!NOTE]
>
> Exposure uses a different scale on Ubuntu and Windows, which is why the values differ.
>
> These values were set in the AFARCO factory environment. Room lighting where your machine is installed may differ, so small adjustments can be needed: if the picture is too dark or too bright, adjust **Exposure** and **Brightness** in small steps until it looks like the reference images below.
>
> **Power Line Frequency:** `1` = 50 Hz, `2` = 60 Hz. In North America (60 Hz mains), set it to `2` to avoid image flicker.

## 10.3 Adjust the TOP Camera on the Demo Board

Adjust the TOP camera while it looks at the **AFARCO PnP Demo board**, so you can judge sharpness and brightness on real pads and silkscreen. The machine must be connected and homed (Section [9.4](https://afarco.com/docs/openpnp-setup/connect-and-home#s-9-4)).

1. Place the **AFARCO PnP Demo board** in the PCB holder and clamp it.
2. In the **Cameras** panel, select **Camera: TOP**.
3. In **Machine Controls → Jog**, choose a jog distance (**10** mm to travel, **1.0** or **0.1** mm to fine-position) and click the **X/Y** arrow buttons until the Demo board fills the camera view.
4. Open **OpenPnpCaptureCamera TOP → Device Settings** (Section [10.1](https://afarco.com/docs/openpnp-setup/cameras#s-10-1)), enter the **TOP** values from the table in Section [10.2](https://afarco.com/docs/openpnp-setup/cameras#s-10-2) and click **Apply**. Compare the picture with the reference result at the end of this section.

![AFARCO PnP Demo board clamped in the PCB holder](images/fig_demo_board.png)

*Figure 20.* AFARCO PnP Demo board clamped in the PCB holder

![Jog the TOP camera over the Demo board: (1) Camera: TOP, (2) X/Y jog buttons, (3) jog distance](images/fig_cam_top_jog.png)

*Figure 21.* Jog the TOP camera over the Demo board: (1) Camera: TOP, (2) X/Y jog buttons, (3) jog distance

> [!CAUTION]
> **Do not lower Z over the board**
>
> Move the head with the **X/Y** buttons only. Do not click the Z ↓ button while the head is over the board: the nozzles can hit the board or its components.

## 10.4 Adjust the BOTTOM Camera on a Nozzle Tip

Adjust the BOTTOM camera while it looks at a nozzle tip held at the camera’s focus height. OpenPnP can move the nozzle there for you.

1. Take the **N065** nozzle tip (marked **CN065**) from the accessory box and push it straight up into the **N1** nozzle holder by hand until it sits firmly (Figure below; see also Section [12.3](https://afarco.com/docs/openpnp-setup/nozzle-tips#s-12-3)).
2. Check that **Machine Controls** shows **Nozzle: N1 - 1-N1-065**.
3. Open **Machine Setup → Nozzle Tips → ReferenceNozzleTip 1-N1-065** and select the **Calibration** tab.
4. Click the red nozzle button (**Position the tool over the bottom camera**). N1 moves over the BOTTOM camera and lowers to **Z = -10**, the camera’s focus height. If the Cameras panel does not switch automatically, select **Camera: BOTTOM**.
5. Open **OpenPnpCaptureCamera BOTTOM → Device Settings**, enter the **BOTTOM** values from the table in Section [10.2](https://afarco.com/docs/openpnp-setup/cameras#s-10-2) and click **Apply**. The nozzle tip should appear sharp, with a clear outline.
6. When you have finished, click **P** under **Z** to raise the nozzle to the safe height.

![Fitting the CN065 nozzle tip to N1 by hand: (1) push straight up, (2) tip seated on N1](images/fig_tip_install.png)

*Figure 22.* Fitting the CN065 nozzle tip to N1 by hand: (1) push straight up, (2) tip seated on N1

![Move nozzle N1 with the N065 tip over the BOTTOM camera from the nozzle tip’s Calibration tab](images/fig_cam_bottom_pos.png)

*Figure 23.* Move nozzle N1 with the N065 tip over the BOTTOM camera from the nozzle tip’s Calibration tab

> [!CAUTION]
> **Only use the red nozzle button**
>
> In the **Calibration** tab, click only the red nozzle button. Do not click **Calibrate** or **Reset**, and do not change the **Nozzle Tip Calibration** values: nozzle tip calibration was completed at the factory (Section [6.1](https://afarco.com/docs/openpnp-setup/import-configuration#s-6-1)).

**Reference result.** The images below show the result to aim for with these settings: a sharp, evenly lit PCB in the TOP camera and a clearly outlined nozzle tip in the BOTTOM camera.

![Reference result: TOP camera (left) and BOTTOM camera (right), factory settings on Ubuntu](images/fig_cam_results.png)

*Figure 24.* Reference result: TOP camera (left) and BOTTOM camera (right), factory settings on Ubuntu
