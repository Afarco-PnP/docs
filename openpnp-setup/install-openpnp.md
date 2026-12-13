# Download and Install OpenPnP

> This page mirrors the [AFARCO documentation](https://afarco.com/docs). The website has the latest version: [afarco.com/docs/openpnp-setup/install-openpnp](https://afarco.com/docs/openpnp-setup/install-openpnp)

> [!TIP]
> **Let an AI agent do it**
>
> A coding agent such as Claude Code or Codex can do Sections 2–6 on your computer and find the serial ports. Copy the prompt from [Set up with an AI agent](https://afarco.com/docs/openpnp-setup#agent-setup).

## 2. Download OpenPnP

Download OpenPnP from [openpnp.org/downloads](https://openpnp.org/downloads/) and select the package for your operating system:

| Operating System | File to Download | Notes |
| --- | --- | --- |
| **Ubuntu Linux** (recommended) | `OpenPnP-linux-main.deb` | Reliable USB communication and best camera bandwidth. |
| **Windows** 64-bit | `OpenPnP-windows-x64-main.exe` | Simple installation; requires the FT232RL driver (Section [4.2.1](https://afarco.com/docs/openpnp-setup/usb-serial-ports#s-4-2-1)). |

> [!NOTE]
>
> If you are installing Ubuntu on a new computer, use an **LTS** release: Ubuntu 24.04 LTS is recommended, 22.04 LTS also works.

## 3. Install OpenPnP

Install OpenPnP 2.6 from the file downloaded in Section [2](https://afarco.com/docs/openpnp-setup/install-openpnp#s-2). Follow the subsection for your operating system: **Section [3.1](https://afarco.com/docs/openpnp-setup/install-openpnp#s-3-1)** for Ubuntu or **Section [3.2](https://afarco.com/docs/openpnp-setup/install-openpnp#s-3-2)** for Windows.

### 3.1 Ubuntu

These instructions apply to Ubuntu 22.04 LTS or later (64-bit). All installation steps are done in the **Terminal**.

> [!IMPORTANT]
>
> Linux commands are **case-sensitive**. Type `sudo`, not `Sudo`, and type each command exactly as shown.

#### 3.1.1 Open the Terminal

1. Press **Ctrl + Alt + T**, or click **Show Applications** (the grid icon at the bottom of the dock), type **Terminal** and open it.
2. Type or paste one command at a time and press **Enter** after each. To paste into the Terminal, use **Ctrl + Shift + V** (not Ctrl + V).
3. Commands that start with `sudo` ask for your account password. **The characters do not appear while you type** — this is normal. Type the password and press **Enter**.
4. If the Terminal asks `Do you want to continue? [Y/n]`, type **Y** and press **Enter**.

#### 3.1.2 Install Java

OpenPnP needs **Java 17** to run. Enter the following commands:

```bash
sudo apt-get update
sudo apt-get install openjdk-17-jdk
```

- `sudo apt-get update` refreshes Ubuntu’s list of available software.
- `sudo apt-get install openjdk-17-jdk` downloads and installs Java 17. This can take a few minutes, depending on your internet connection.

Check that Java is installed:

```bash
java -version
# Expected: the first line starts with  openjdk version "17
```

> [!NOTE]
>
> If Java is not installed, OpenPnP will **fail silently** — clicking its icon does nothing and no error is shown.

#### 3.1.3 Install OpenPnP

1. Go to the folder that contains the downloaded file (usually **Downloads**) and list the .deb files to see the exact file name.
2. Install the file. Keep the `./` in front of the file name — it tells Ubuntu to install the file from the current folder.

```bash
cd ~/Downloads
ls *.deb
# The list shows the exact file name, for example  OpenPnP-linux-main.deb

sudo apt install ./OpenPnP-linux-main.deb
```

- If your file name is different, type the first few letters (for example `./Open`) and press **Tab** to complete it automatically.
- A message such as `N: Download is performed unsandboxed as root…` may appear at the end. It is only a notice and can be ignored.

#### 3.1.4 Find the OpenPnP Icon

1. Click **Show Applications** and type **OpenPnP**. The OpenPnP icon appears in the results.
2. Optional: right-click the icon and select **Add to Favorites (Pin to Dash)** so that OpenPnP is always on the dock.
3. Do not configure anything yet. You will start OpenPnP for the first time in Section [5](https://afarco.com/docs/openpnp-setup/import-configuration#s-5).

### 3.2 Windows

These instructions apply to Windows 10 or 11 (64-bit). The Windows installer already includes Java, so no separate Java installation is needed.

#### 3.2.1 Run the Installer

1. Open the **Downloads** folder and double-click `OpenPnP-windows-x64-main.exe`.
2. If Windows shows **Windows protected your PC**, click **More info**, then **Run anyway**.
3. If **User Account Control** asks whether to allow the app to make changes, click **Yes**.

#### 3.2.2 Complete the Setup Wizard

1. Click **Next** on the welcome page.
2. Keep the default installation folder (`C:\Program Files\openpnp`) and click **Next**.
3. Keep the default Start menu folder and click **Next**. Select **Create a desktop icon** if you want a shortcut on the desktop.
4. Wait for the installation to finish and click **Finish**. If the last page offers to start OpenPnP, clear that option — you will start it in Section [5](https://afarco.com/docs/openpnp-setup/import-configuration#s-5).

#### 3.2.3 Find the OpenPnP Icon

1. Open the **Start** menu and type **OpenPnP**. The OpenPnP icon appears in the results.
2. Optional: right-click the icon and select **Pin to taskbar** for quick access.
