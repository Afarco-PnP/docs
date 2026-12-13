# Connection Overview

> This page mirrors the [AFARCO documentation](https://afarco.com/docs). The website has the latest version: [afarco.com/docs/openpnp-setup/connection-overview](https://afarco.com/docs/openpnp-setup/connection-overview)

The computer connects to the AFARCO PnP with **four USB cables**: two data connections, each handled by its own driver in OpenPnP, and two USB cameras.

- **Main controller** (motion, nozzles, vacuum, lighting, etc.) — communicates through the **GcodeAsyncDriver**.
- **USB-to-RS485 adapter (FT232RL)** — connects to all AF Feeders on a shared RS485 bus and communicates through the **GcodeDriver AF FEEDER**.
- **TOP camera** — on the head, looking down at the PCB and feeders.
- **BOTTOM camera** — fixed to the machine, looking up at parts held on the nozzles.

![Connection diagram: computer to AFARCO PnP (four USB connections)](images/fig_connection.png)

*Figure 2.* Connection diagram: computer to AFARCO PnP (four USB connections)

| Device | In OpenPnP | Ubuntu | Windows |
| --- | --- | --- | --- |
| Main controller | GcodeAsyncDriver | `ttyACM0` | `COMx` |
| RS485 adapter (FT232RL) → AF Feeders | GcodeDriver AF FEEDER | `ttyUSB0` | `COMy` |
| TOP camera | OpenPnpCaptureCamera TOP | USB camera | USB camera |
| BOTTOM camera | OpenPnpCaptureCamera BOTTOM | USB camera | USB camera |

> [!TIP]
>
> Connect the two cameras to separate USB ports directly on the computer rather than through one shared hub, so that each camera has enough bandwidth. The serial ports are selected in Section [8](https://afarco.com/docs/openpnp-setup/serial-ports) and the camera devices in Section [10](https://afarco.com/docs/openpnp-setup/cameras).
