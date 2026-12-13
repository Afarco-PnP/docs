# Select the Serial Ports

> This page mirrors the [AFARCO documentation](https://afarco.com/docs). The website has the latest version: [afarco.com/docs/openpnp-setup/serial-ports](https://afarco.com/docs/openpnp-setup/serial-ports)

The AFARCO configuration files work on both Windows and Ubuntu, but **USB port names differ between the two operating systems**, so you must select the correct ports for your computer. Change only the **Port** setting; leave all other parameters (Baud, Flow Control, etc.) as supplied.

| Driver | Ubuntu | Windows | Baud | Flow Control |
| --- | --- | --- | --- | --- |
| GcodeAsyncDriver | `ttyACM0` | `COMx` | 115200 | RtsCts |
| GcodeDriver AF FEEDER | `ttyUSB0` | `COMy` | 115200 | Off |

Before you begin: power on the AFARCO PnP and connect all USB cables to the computer, then start OpenPnP.

## 8.1 Ubuntu

**Main controller — GcodeAsyncDriver:**

1. Open the **Machine Setup** tab.
2. Expand **Drivers** and select **GcodeAsyncDriver**.
3. On the **Configuration** tab, under **Serial Port**, set **Port** to `ttyACM0`.
4. Click **Apply**.

![GcodeAsyncDriver — set Port to ttyACM0 (Ubuntu)](images/fig_a1.png)

*Figure 5.* GcodeAsyncDriver — set Port to ttyACM0 (Ubuntu)

**AF Feeders — GcodeDriver AF FEEDER:**

1. Under **Machine Setup → Drivers**, select **GcodeDriver AF FEEDER**.
2. On the **Configuration** tab, under **Serial Port**, set **Port** to `ttyUSB0`.
3. Click **Apply**.

![GcodeDriver AF FEEDER — set Port to ttyUSB0 (Ubuntu)](images/fig_a2.png)

*Figure 6.* GcodeDriver AF FEEDER — set Port to ttyUSB0 (Ubuntu)

> [!TIP]
>
> If more than one port is listed (for example, `ttyACM0` and `ttyACM1`), run `ls -l /dev/serial/by-id/` in a Terminal to see which port belongs to which device.

## 8.2 Windows

Follow the same procedure as in Section [8.1](https://afarco.com/docs/openpnp-setup/serial-ports#s-8-1), selecting the COM ports instead:

- **GcodeAsyncDriver** → the COM port of the main controller (**COMx**).
- **GcodeDriver AF FEEDER** → the COM port of the FT232RL adapter (**COMy**).

Use the COM numbers identified in Device Manager (Section [4.2.2](https://afarco.com/docs/openpnp-setup/usb-serial-ports#s-4-2-2)).

![Windows example: GcodeAsyncDriver — Port set to COM6](images/fig_a1_win.png)

*Figure 7.* Windows example: GcodeAsyncDriver — Port set to COM6

![Windows example: GcodeDriver AF FEEDER — Port set to COM9](images/fig_a2_win.png)

*Figure 8.* Windows example: GcodeDriver AF FEEDER — Port set to COM9

COM6 and COM9 are examples only. The numbers on your computer will differ; always use the numbers shown in Device Manager.

> [!IMPORTANT]
> **Restart OpenPnP**
>
> After selecting the ports and clicking **Apply** for both drivers, close OpenPnP completely and start it again for the changes to take effect.
