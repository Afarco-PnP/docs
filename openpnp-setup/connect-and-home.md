# Connect and Home the Machine

> This page mirrors the [AFARCO documentation](https://afarco.com/docs). The website has the latest version: [afarco.com/docs/openpnp-setup/connect-and-home](https://afarco.com/docs/openpnp-setup/connect-and-home)

1. In the **Machine Controls** panel (lower left), click the green **Power** button.
2. Wait while OpenPnP establishes communication.
3. The connection is successful when the **Power** button turns from green to red, the jog buttons become active, the **Home** button shows a **yellow house** (machine not homed yet), and OpenPnP reports no errors.

![Before and after clicking Power: the Power button turns red and the Home icon turns yellow](images/fig_connect_state.png)

*Figure 9.* Before and after clicking Power: the Power button turns red and the Home icon turns yellow

> [!CAUTION]
> **Do not click Home yet**
>
> Before the first homing, always check the home sensors (Section [9.2](https://afarco.com/docs/openpnp-setup/connect-and-home#s-9-2)) and prepare the axes (Section [9.3](https://afarco.com/docs/openpnp-setup/connect-and-home#s-9-3)).
>
> Do not unplug a USB cable while OpenPnP is running. The port may be renamed (for example, `ttyACM0` becomes `ttyACM1`), which can require a computer restart. Always close OpenPnP before unplugging.

## 9.1 If the Connection Fails

If OpenPnP cannot communicate with the controller or the AF Feeder bus, it shows an **Error** dialog and the machine stays disconnected. The message always starts with the **driver name** and the **port** it tried to use, followed by what went wrong. In the example below, the main controller driver (**GcodeAsyncDriver**) could not read from **COM22**.

![Connection error: the GcodeAsyncDriver could not read from COM22](images/fig_conn_error.png)

*Figure 10.* Connection error: the GcodeAsyncDriver could not read from COM22

The driver name tells you which cable to check: **GcodeAsyncDriver** is the main controller (`ttyACM0` / `COMx`); **GcodeDriver AF FEEDER** is the RS485 adapter for the feeders (`ttyUSB0` / `COMy`). The table lists the messages you are most likely to see.

| Message (port name first) | What it means | What to do |
| --- | --- | --- |
| `IO Error on reading from the controller.` | The port could not be opened or read. Most often the selected port does not exist on this computer: wrong COM number, cable not plugged in, machine not powered on, or the port is already open in another program. | Check power and cables. Compare the port with Device Manager (Section [4.2.2](https://afarco.com/docs/openpnp-setup/usb-serial-ports#s-4-2-2)) or `ls /dev/ttyACM* /dev/ttyUSB*` (Ubuntu). Close other serial programs. Correct the port (Section [8](https://afarco.com/docs/openpnp-setup/serial-ports)). |
| `IO Error on writing to the controller.` | The connection was lost while OpenPnP was sending: cable unplugged or loose, or the controller lost power or reset. | Close OpenPnP, reseat the USB cable, power-cycle the machine, then start OpenPnP again. |
| `timeout waiting for response to …` | The port opened, but no valid reply arrived within the timeout (20 s by default). Typical causes: the two ports are swapped between the drivers, wrong baud rate, or the controller is still starting up. | Check that the controller port is on GcodeAsyncDriver and the RS485 port on AF FEEDER (Section [8](https://afarco.com/docs/openpnp-setup/serial-ports)). Leave Baud at 115200. Wait about 10 s after powering on before clicking Power. |
| `error response from controller: …` | The controller answered but rejected a command. This usually means the configuration files or `config.txt` were modified. | Restore the supplied files (Section [6.5](https://afarco.com/docs/openpnp-setup/import-configuration#s-6-5) or [14](https://afarco.com/docs/openpnp-setup/backup-and-restore)). If the error remains, contact AFARCO support with the full message. |
| Port missing from the **Port** list | The port was not present when OpenPnP started, or the driver is missing (Windows FT232RL). | Power on the machine, connect both cables, install the driver (Section [4.2.1](https://afarco.com/docs/openpnp-setup/usb-serial-ports#s-4-2-1)), then restart OpenPnP. |
| “Permission denied” (Ubuntu) | The user account cannot open serial ports. | Add the account to the dialout group (Section [4.1.1](https://afarco.com/docs/openpnp-setup/usb-serial-ports#s-4-1-1)) and restart the computer. |

> [!CAUTION]
> **Before and after clicking Power**
>
> **Power on the machine and connect both USB cables before starting OpenPnP.** OpenPnP reads the list of serial ports when it starts; a port that appears later is not available until OpenPnP is restarted.
>
> **Only one program can use a serial port at a time.** Close serial terminals (for example PuTTY, Arduino Serial Monitor, Pronterface) and any second OpenPnP window before clicking Power.
>
> **Click Power once and wait.** Connecting takes a few seconds; a timeout error can take up to about 20 seconds to appear. Do not click Power repeatedly or use other buttons while connecting.
>
> **A new drive also appears on the computer.** This is the SD card inside the controller (it holds `config.txt`) and is normal. Do not format the drive and do not edit, rename or delete its files. If Windows offers to format or scan the drive, click **Cancel**.
>
> **After any connection error:** click **OK**, correct the cause, click **Apply** in the driver if you changed a setting, close and restart OpenPnP, then click **Power** again.
>
> **Windows:** a COM number can change if a cable is moved to a different USB socket. Always use the same sockets, and recheck Device Manager if the error appears after moving a cable.

## 9.2 Check the Home Sensors with M119

The AFARCO PnP uses three optical home sensors, one each for X, Y and Z. Before the first homing, confirm that every sensor responds. A loose connector or faulty sensor can let an axis run into its mechanical end, so **this check is essential**.

![Location of the X, Y and Z home sensors (3D rendering)](images/fig_sensors.png)

*Figure 11.* Location of the X, Y and Z home sensors (3D rendering)

![Z home sensor on the head (front view, cover removed)](images/fig_zhead.png)

*Figure 12.* Z home sensor on the head (front view, cover removed)

**How to trigger a sensor:** these are slotted optical sensors. Insert a thin, opaque object — a piece of card or a plastic ruler — fully into the sensor slot. The red indicator LED on the sensor lights up when it is triggered.

| Sensor | Location | Not triggered | Triggered |
| --- | --- | --- | --- |
| X | On the head carriage, beside the X rail | `X_max:0` | `X_max:1` |
| Y | On the Y-axis motor bracket | `Y_max:0` | `Y_max:1` |
| Z | On the head, upper right (EE-SX674) | `Z_max:0` | `Z_max:1` |

1. Open **Machine Setup → Drivers → GcodeAsyncDriver** and select the **Console** tab.
2. Type `M119` in the **Command line** field.
3. With no sensor triggered, click **Send**. All three values must read `0`.
4. Trigger the **X** sensor and keep it triggered, then click **Send**. `X_max` must change to `1` while Y and Z stay at `0`. Remove the object.
5. Repeat step 4 for the **Y** sensor and then the **Z** sensor.

![GcodeAsyncDriver Console: (1) Console tab, (2) type M119, (3) Send](images/fig_m119_console.png)

*Figure 13.* GcodeAsyncDriver Console: (1) Console tab, (2) type M119, (3) Send

![Expected M119 responses (example)](images/fig_m119_states.png)

*Figure 14.* Expected M119 responses (example)

> [!TIP]
>
> It is easiest with two people: one holds the object in the sensor slot while the other clicks **Send**.
>
> The part after `pins-` repeats the same states by controller input pin: X = P1.29, Y = P1.28, Z = P1.27.

> [!CAUTION]
> **Do not home if any check fails**
>
> Stop and do not home the machine if a value does not change to `1` when its sensor is triggered, shows `1` with nothing in the slot, or if the wrong axis changes. Check the sensor cable and connector, then contact AFARCO support.

## 9.3 Prepare the Axes for Homing

Homing starts from the middle of the machine so that every axis has room to travel to its sensor, and Z homes correctly only from the balanced position.

1. Slowly move the **gantry (X beam)** and the **head** by hand to the middle of the machine, away from every end. Push evenly; never force an axis.
2. Balance the Z axis: gently move the nozzles until the **N1 and N2 nozzle tips are at the same height**.

![Before homing: head and gantry in the middle of travel, N1 and N2 level (3D rendering)](images/fig_center3d.png)

*Figure 15.* Before homing: head and gantry in the middle of travel, N1 and N2 level (3D rendering)

![Z axis balanced: N1 and N2 nozzle tips level](images/fig_balance.png)

*Figure 16.* Z axis balanced: N1 and N2 nozzle tips level

> [!NOTE]
>
> If an axis cannot be moved by hand, the motors are holding their position. Click the **Power** button to disconnect (it turns green), move the axes, then click **Power** again to reconnect.

## 9.4 Home the Machine

1. Click the yellow **Home** button in the **Machine Controls** panel.
2. The axes home in this order: **X and Y first**, travelling to their sensors at the maximum end of each axis, then **Z last** — Z finds its sensor and returns to the balanced position (Z = 0). This is the **physical home** position of the machine.
3. Wait until all movement stops and the coordinates at the lower right of the window are updated.
4. Homing is complete when the **Home** icon changes from **yellow** (not homed) to **black** (homed).

![Home icon before homing (yellow) and after successful homing (black)](images/fig_home_state.png)

*Figure 17.* Home icon before homing (yellow) and after successful homing (black)

> [!CAUTION]
>
> Keep your hands clear of the machine while it homes. If an axis moves the wrong way or does not stop at its sensor, switch off the machine power immediately and repeat Section [9.2](https://afarco.com/docs/openpnp-setup/connect-and-home#s-9-2).

> [!NOTE]
>
> Fiducial (visual) homing is **disabled on delivery**. Enable it only after physical homing works and the cameras are set up (Section [11](https://afarco.com/docs/openpnp-setup/fiducial-homing)).
