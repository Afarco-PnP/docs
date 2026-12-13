# Computer requirements

> This page mirrors the [AFARCO documentation](https://afarco.com/docs). The website has the latest version: [afarco.com/docs/getting-started/computer-requirements](https://afarco.com/docs/getting-started/computer-requirements)

The AFARCO PnP is driven by **OpenPnP 2.6** on a computer next to the machine. The computer talks to the machine over four USB connections: two cameras and two data connections.

| Item | Requirement |
|---|---|
| **Operating system** | **Ubuntu Linux 22.04 LTS or later** (recommended; 24.04 LTS preferred) or **Windows 10/11, 64-bit** |
| **Software** | OpenPnP 2.6. On Ubuntu it needs Java 17; the Windows installer includes Java. |
| **USB ports** | At least **3** free USB ports, 4 recommended (see below) |
| **Rights** | Administrator (sudo) rights, to install OpenPnP and the drivers |

> [!TIP]
> **Why Ubuntu is recommended**
>
> Ubuntu gives the most reliable USB communication and the best camera bandwidth. Windows works too and is simpler to install, but needs the FT232RL driver for the feeder bus.

## The four USB connections

| Connection | What it carries | Where to plug it |
|---|---|---|
| **Top camera** | Video of the head camera | Its own USB port, directly on the computer |
| **Bottom camera** | Video of the bottom camera | Its own USB port, directly on the computer |
| **USB MAIN** | The motion controller (serial port) | A computer port, or a USB hub |
| **USB RS485** | The AF Feeder bus (FT232RL serial port) | A computer port, or a USB hub |

Connect each camera to its own port for stable bandwidth. The two data connections, USB MAIN and USB RS485, can share one port through a USB hub, so three free ports are the minimum. With four ports, plug every cable in directly.

> [!IMPORTANT]
>
> Do not put a camera on a USB hub. Two cameras on one port or hub can run out of bandwidth, and the image freezes or drops frames.

## Next

- **[OpenPnP 2.6 Setup Guide](https://afarco.com/docs/openpnp-setup)** (OpenPnP setup): Install OpenPnP, import your configuration and home the machine.
- **[Connection overview](https://afarco.com/docs/openpnp-setup/connection-overview)** (Section 1): How the four cables reach the machine.
