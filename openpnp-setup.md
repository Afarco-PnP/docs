# OpenPnP 2.6 Setup and Getting Started Guide

> This page mirrors the [AFARCO documentation](https://afarco.com/docs). The website has the latest version: [afarco.com/docs/openpnp-setup](https://afarco.com/docs/openpnp-setup)

*Part 1 · Initial software setup for Ubuntu Linux and Windows · Revision 1.0 · December 2026*

Every AFARCO PnP is shipped with its own **machine-specific configuration file set**. Before leaving our facility, each machine is configured and calibrated almost entirely, so you can start production right away without spending time or effort on calibration.

The AFARCO PnP is controlled by **OpenPnP 2.6**, an open-source pick-and-place application. We use the standard, unmodified OpenPnP release; all machine-specific settings are contained in the supplied configuration files.

This guide takes you from downloading the software to the first homing of the machine (Sections [1](https://afarco.com/docs/openpnp-setup/connection-overview)–[9](https://afarco.com/docs/openpnp-setup/connect-and-home)), then through camera, homing, nozzle and feeder setup (Sections [10](https://afarco.com/docs/openpnp-setup/cameras)–[14](https://afarco.com/docs/openpnp-setup/backup-and-restore)). The connection process consists of six steps:

![AFARCO PnP setup workflow](openpnp-setup/images/fig_flow.png)

*Figure 1.* AFARCO PnP setup workflow

## What you need

- A computer running **Ubuntu Linux 22.04 LTS or later** (recommended; 24.04 LTS preferred) or **Windows 10/11, 64-bit**, with at least three free USB ports, four recommended (see [Computer requirements](https://afarco.com/docs/getting-started/computer-requirements)).
- The USB cables supplied with the machine (two data cables and two camera cables).
- The AFARCO configuration files for your machine (download link or included SD card).
- Administrator (sudo) rights on the computer.

## Set up with an AI agent

A coding agent on the computer that will run OpenPnP can install the software and find the serial ports for you (Sections 2–6). It stops whenever you have to click, restart or plug something in, and it never moves the machine.

Open a terminal on that computer, start Claude Code (`claude`), Codex (`codex`) or another agent that can run commands there, and paste the prompt below.

**The agent:**

- Checks the operating system and installs Java 17 on Ubuntu
- Installs OpenPnP 2.6 from openpnp.org
- Adds your user to the serial port groups on Ubuntu
- Backs up .openpnp2 and copies in your four configuration files
- Finds which serial port is the controller and which the feeder bus
- Writes a setup report you can send to AFARCO support

**You:**

- Read the prompt before you paste it
- Approve commands that need sudo or administrator rights
- Click through the Windows installer, security prompts and FT232RL driver
- Restart the computer, power the machine and plug in the cables
- Start and close OpenPnP the first time
- Select the ports and home the machine in OpenPnP (Sections 8 and 9)

```text
You are helping me install the software for my AFARCO PnP pick-and-place machine on this computer. Work through the steps below one at a time and tell me what you are doing.

The full instructions are in the AFARCO documentation. Read these pages before you start, and follow them wherever this prompt is not detailed enough:
- https://afarco.com/docs/openpnp-setup/install-openpnp.md
- https://afarco.com/docs/openpnp-setup/usb-serial-ports.md
- https://afarco.com/docs/openpnp-setup/import-configuration.md
Index of all pages: https://afarco.com/llms.txt

Rules:
- Never move the machine. Do not home or jog it, do not send it G-code and do not open its serial ports.
- Do not change the contents of the AFARCO configuration files (machine.xml, parts.xml, packages.xml, vision-settings.xml). Copy them exactly as they are.
- Download OpenPnP only from openpnp.org, the package the guide names for this operating system.
- Tell me before any command that needs sudo or administrator rights. Stop and wait whenever I have to click, restart or plug something in myself.
- If anything does not match the guide, stop and ask me.

Steps:
1. Check that this computer runs Ubuntu 22.04 LTS or later, or Windows 10/11 64-bit. Stop if it does not.
2. Install OpenPnP 2.6 (Sections 2 and 3). On Ubuntu, install Java 17 first and check it with java -version. On Windows the installer includes Java; I click through the installer and the Windows security prompts myself.
3. Prepare the USB serial ports (Section 4). On Ubuntu, add my user to the dialout and video groups and remind me to restart the computer. On Windows, ask me to install the FT232RL driver from the AFARCO files.
4. Ask me where my AFARCO configuration files are (download link or SD card).
5. Ask me to start OpenPnP once and close it completely (Section 5). Check that the .openpnp2 folder exists and that OpenPnP is no longer running.
6. Back up the .openpnp2 folder, then copy machine.xml, parts.xml, packages.xml and vision-settings.xml into it (Section 6).
7. Ask me to power on the machine and connect both data USB cables. Then find the two serial ports, without opening them: the main controller and the FT232RL USB-to-RS485 adapter of the AF Feeders (Section 4).
8. Write a short report to afarco-setup-report.txt in my home folder and show it to me: the operating system, the Java and OpenPnP versions, where the backup is, and which port belongs to GcodeAsyncDriver and which to GcodeDriver AF FEEDER. Then tell me to continue with Section 8, Select the Serial Ports, in OpenPnP myself.
```

## In this guide

- **[Connection Overview](https://afarco.com/docs/openpnp-setup/connection-overview)** (Section 1)
- **[Download and Install OpenPnP](https://afarco.com/docs/openpnp-setup/install-openpnp)** (Section 2–3)
- **[Prepare the USB Serial Ports](https://afarco.com/docs/openpnp-setup/usb-serial-ports)** (Section 4)
- **[Import the AFARCO Configuration](https://afarco.com/docs/openpnp-setup/import-configuration)** (Section 5–6)
- **[OpenPnP at a Glance](https://afarco.com/docs/openpnp-setup/openpnp-at-a-glance)** (Section 7)
- **[Select the Serial Ports](https://afarco.com/docs/openpnp-setup/serial-ports)** (Section 8)
- **[Connect and Home the Machine](https://afarco.com/docs/openpnp-setup/connect-and-home)** (Section 9)
- **[Set Up the Cameras](https://afarco.com/docs/openpnp-setup/cameras)** (Section 10)
- **[Enable Fiducial Homing](https://afarco.com/docs/openpnp-setup/fiducial-homing)** (Section 11)
- **[Nozzles and Nozzle Tips](https://afarco.com/docs/openpnp-setup/nozzle-tips)** (Section 12)
- **[AF Feeder Setup](https://afarco.com/docs/openpnp-setup/af-feeders)** (Section 13)
- **[Backup and Restore](https://afarco.com/docs/openpnp-setup/backup-and-restore)** (Section 14)
- **[Troubleshooting](https://afarco.com/docs/openpnp-setup/troubleshooting)** (Section 15)
