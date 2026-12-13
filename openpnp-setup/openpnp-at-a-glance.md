# OpenPnP at a Glance

> This page mirrors the [AFARCO documentation](https://afarco.com/docs). The website has the latest version: [afarco.com/docs/openpnp-setup/openpnp-at-a-glance](https://afarco.com/docs/openpnp-setup/openpnp-at-a-glance)

With the AFARCO configuration loaded, take a moment to get to know the OpenPnP window. The rest of this guide refers to these areas by name.

![The OpenPnP main window with the AFARCO configuration](images/fig_glance.png)

*Figure 4.* The OpenPnP main window with the AFARCO configuration

| # | Area | What it is for |
| --- | --- | --- |
| 1 | Menu bar | Open and save jobs, **File → Save Configuration**, Machine and Help menus |
| 2 | Cameras | Live image from the TOP or BOTTOM camera; select the camera in the list at the top |
| 3 | Machine Controls | Select the tool (N1, N2, camera); **Power** and **Home** buttons; jog X/Y/Z/C; Actuators tab |
| 4 | Tabs | Job, Panels, Boards, Parts, Packages, Vision, **Feeders**, **Machine Setup**, **Issues & Solutions**, **Log** |
| 5 | Machine Setup tree | Every part of the machine: heads, nozzles, nozzle tips, cameras, actuators, drivers. Tick **Expand** to open the whole tree |
| 6 | Settings panel | Settings of the item selected in the tree. Changes take effect only after you click **Apply** (lower right) |
| 7 | Status bar | Messages from OpenPnP and job progress |
| 8 | DRO (coordinates) | Current X, Y, Z, C of the selected tool |

## 7.1 Tools Used in This Guide

| Tool | Where to find it | Used in |
| --- | --- | --- |
| Driver settings and Console | Machine Setup → Drivers → GcodeAsyncDriver / GcodeDriver AF FEEDER | Sections [8](https://afarco.com/docs/openpnp-setup/serial-ports) and [9.2](https://afarco.com/docs/openpnp-setup/connect-and-home#s-9-2) |
| Power and Home buttons | Machine Controls (area 3) | Sections [9](https://afarco.com/docs/openpnp-setup/connect-and-home) and [11](https://afarco.com/docs/openpnp-setup/fiducial-homing) |
| Jog buttons and tool selector | Machine Controls → Jog tab | Sections [12](https://afarco.com/docs/openpnp-setup/nozzle-tips) and [13](https://afarco.com/docs/openpnp-setup/af-feeders) |
| Actuators (LED TOP, LED BOT, PUMP, AF FEEDER, H1:VC1, H1:VC2) | Machine Controls → Actuators tab | Sections [10](https://afarco.com/docs/openpnp-setup/cameras) and [13](https://afarco.com/docs/openpnp-setup/af-feeders) |
| Camera device settings | Machine Setup → Heads → ReferenceHead H1 → Cameras (TOP); Machine Setup → Cameras (BOTTOM) | Section [10](https://afarco.com/docs/openpnp-setup/cameras) |
| Homing settings | Machine Setup → Heads → ReferenceHead H1 | Section [11](https://afarco.com/docs/openpnp-setup/fiducial-homing) |
| Nozzles and nozzle tips | Machine Setup → Heads → ReferenceHead H1 → Nozzles; Machine Setup → Nozzle Tips | Section [12](https://afarco.com/docs/openpnp-setup/nozzle-tips) |
| Feeders | Feeders tab | Section [13](https://afarco.com/docs/openpnp-setup/af-feeders) |
| Issues & Solutions, Log | Tabs of the same name | Sections [6.1](https://afarco.com/docs/openpnp-setup/import-configuration#s-6-1) and [15](https://afarco.com/docs/openpnp-setup/troubleshooting) |

> [!TIP]
>
> After changing any setting, click **Apply**. OpenPnP saves the configuration when it closes; you can also save at any time with **File → Save Configuration**.
>
> A full tour of every tab, the menus and the keyboard shortcuts is given in [**Part 2: Operation Handbook**](https://afarco.com/docs/handbook).
