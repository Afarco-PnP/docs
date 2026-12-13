# Enable Fiducial Homing

> This page mirrors the [AFARCO documentation](https://afarco.com/docs). The website has the latest version: [afarco.com/docs/openpnp-setup/fiducial-homing](https://afarco.com/docs/openpnp-setup/fiducial-homing)

Fiducial homing refines the physical home position with the TOP camera: after the axes reach their sensors, the camera locates the homing fiducial and corrects the position. Enable it only when physical homing works (Section [9.4](https://afarco.com/docs/openpnp-setup/connect-and-home#s-9-4)) and the TOP camera shows a clear image (Section [10](https://afarco.com/docs/openpnp-setup/cameras)).

1. Open **Machine Setup → Heads → ReferenceHead H1**, **Configuration** tab.
2. Under **Locations**, change **Homing Method** from **None** to **ResetToFiducialLocation**.
3. Click **Apply**.
4. Click **Home**. After physical homing, the machine moves the TOP camera over the homing fiducial and corrects its position.

![ReferenceHead H1: (1) Homing Method, (2) Visual Test / Visual Home](images/fig_homing.png)

*Figure 25.* ReferenceHead H1: (1) Homing Method, (2) Visual Test / Visual Home

> [!TIP]
>
> After changing the Homing Method, you can click **Visual Test** to check that the camera recognizes the fiducial before homing.

> [!CAUTION]
>
> Do not change the **Homing Fiducial** X/Y values and do not move the fiducial on the machine. Every location captured in Machine Setup depends on it.
