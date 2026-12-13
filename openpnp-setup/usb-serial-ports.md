# Prepare the USB Serial Ports

> This page mirrors the [AFARCO documentation](https://afarco.com/docs). The website has the latest version: [afarco.com/docs/openpnp-setup/usb-serial-ports](https://afarco.com/docs/openpnp-setup/usb-serial-ports)

The AFARCO PnP talks to the computer through two USB serial ports: the **main controller** and the **FT232RL USB-to-RS485 adapter** for the AF Feeders (Section [1](https://afarco.com/docs/openpnp-setup/connection-overview)). Prepare them on your operating system before starting OpenPnP: **Section [4.1](https://afarco.com/docs/openpnp-setup/usb-serial-ports#s-4-1)** for Ubuntu or **Section [4.2](https://afarco.com/docs/openpnp-setup/usb-serial-ports#s-4-2)** for Windows.

## 4.1 Ubuntu

### 4.1.1 Grant USB and Camera Access

By default, Ubuntu does not let a normal user open serial ports. Add your account to the **dialout** group (serial ports) and the **video** group (cameras):

```bash
sudo usermod -aG dialout $USER
sudo usermod -aG video $USER
```

`$USER` is replaced automatically by your user name, so type the commands exactly as shown.

1. **Restart the computer.** The new group membership only takes effect after a restart (logging out is not always enough).
2. Open a Terminal and run `groups`. The output must include `dialout` and `video`.

### 4.1.2 Check the Serial Ports

Ubuntu includes a built-in driver for the FT232RL chip, so **no driver installation is required**. To check that both ports are detected:

1. Power on the AFARCO PnP and connect both **data** USB cables to the computer.
2. Run the command below:

```bash
ls /dev/ttyACM* /dev/ttyUSB*
# Expected output:  /dev/ttyACM0  /dev/ttyUSB0
```

| Port | Device | Used by |
| --- | --- | --- |
| `/dev/ttyACM0` | Main controller | GcodeAsyncDriver |
| `/dev/ttyUSB0` | FT232RL USB-to-RS485 adapter (AF Feeders) | GcodeDriver AF FEEDER |

If a port is missing, check the machine power and the USB cable, then run the command again. The numbers can differ (for example `ttyACM1`) if other USB serial devices are connected.

## 4.2 Windows

### 4.2.1 Install the FT232RL Driver

1. Open the supplied **FT232RL DRIVER** folder.
2. Right-click the .zip file, select **Extract All…**, then click **Extract**.
3. Open the extracted folder and double-click the driver installer. Click **Yes** in User Account Control, then **Extract** / **Next** and **Finish**.

Windows 10/11 may also install the driver automatically through Windows Update when the cable is first connected. Either way, the adapter must appear without a yellow warning icon in Device Manager (Section [4.2.2](https://afarco.com/docs/openpnp-setup/usb-serial-ports#s-4-2-2)).

### 4.2.2 Identify the COM Port Numbers

Windows assigns a **COM** number to each USB serial device; these numbers vary from one computer to another. To find them:

1. Power on the AFARCO PnP and connect both data USB cables to the computer.
2. Right-click the Start button and select **Device Manager**, then expand **Ports (COM & LPT)**.
3. The main controller typically appears as **USB Serial Device (COMx)**; the FT232RL adapter typically appears as **USB Serial Port (COMy)**.
4. If you are unsure, unplug one cable at a time and note which entry disappears. Record both COM numbers for use in Section [8](https://afarco.com/docs/openpnp-setup/serial-ports).
