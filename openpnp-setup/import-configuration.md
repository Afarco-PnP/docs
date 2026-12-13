# Import the AFARCO Configuration

> This page mirrors the [AFARCO documentation](https://afarco.com/docs). The website has the latest version: [afarco.com/docs/openpnp-setup/import-configuration](https://afarco.com/docs/openpnp-setup/import-configuration)

## 5. Launch OpenPnP for the First Time

The first launch creates the **.openpnp2** configuration folder and its default files. This step is required before you import the AFARCO configuration.

1. Start OpenPnP and wait until it has fully loaded.
2. If prompted, allow OpenPnP to initialize and create its default configuration files.
3. Close OpenPnP.

> [!CAUTION]
>
> Make sure OpenPnP is **completely closed** before continuing. OpenPnP saves its active configuration on exit and will **overwrite** any files you have just copied.

## 6. Import the AFARCO PnP Configuration

The configuration files for **your specific machine** are supplied with it, either as a download link or on the included SD card. Importing them transfers all factory settings and calibration data to OpenPnP on your computer.

### 6.1 Factory Pre-Configuration

Before shipment, every AFARCO PnP goes through a structured inspection and calibration process. The following work has already been completed on your machine and is contained in its configuration files:

| Area | Factory Calibration Performed |
| --- | --- |
| Motion system | Wiring, switches and supply voltages verified; stepper microstepping and motor current set; axis resolution (steps/mm) configured |
| Homing | Repeatable mechanical home position established; fiducial-based visual homing configured |
| Head (N1/N2) | Nozzle alignment and head offsets for N1 and N2; nozzle-to-camera offsets |
| Nozzle tips | Nozzle tip calibration with runout compensation (bottom camera) |
| Cameras | Focus set and lens locked; orientation, image quality and units-per-pixel verified; Advanced Camera Calibration (lens distortion and scale at multiple Z heights) |
| AF Feeders | Communication, addressing and feed operation tested; pick location and pick height set |
| Output check (actuators) | Each output switched on and off from OpenPnP and verified: **TOP camera light**, **BOTTOM camera light**, **N1 vacuum valve**, **N2 vacuum valve** and **vacuum pump** |
| Final validation | Real component pick-and-place test for end-to-end accuracy and repeatability; final inspection and configuration file packaging |

> [!NOTE]
>
> You do not need to repeat these calibrations. Do not edit the configuration files manually.
>
> OpenPnP’s **Issues & Solutions** tab may still list calibration suggestions. When you use the AFARCO-supplied configuration files, these suggestions can be safely ignored, because the items have already been calibrated at the factory. Following them is optional, not required.
>
> If recalibration is ever needed, contact AFARCO support.

### 6.2 Supplied Files

| File | Contents | Copy to .openpnp2 |
| --- | --- | --- |
| `machine.xml` | Machine configuration: axes, drivers, cameras, heads, nozzle tips, actuators, feeders | Yes |
| `parts.xml` | Parts library | Yes |
| `packages.xml` | Package (footprint) library | Yes |
| `vision-settings.xml` | Vision settings used for calibration and operation | Yes |
| `config.txt` | Main controller configuration; stored on the SD card of the main controller board (already installed) | No — keep on the SD card |
| **FT232RL DRIVER** (folder) | Windows driver for the FT232RL USB-to-RS485 adapter (Section [4.2.1](https://afarco.com/docs/openpnp-setup/usb-serial-ports#s-4-2-1)) | No |
| `Setting Camera Down.png`, `Setting Camera UP.png` | Reference images of the TOP and BOTTOM camera settings (Section [10.2](https://afarco.com/docs/openpnp-setup/cameras#s-10-2)) | No |

> [!NOTE]
>
> `machine.xml` contains calibration data unique to your machine. Use only the file set supplied with your machine — never files from another AFARCO PnP.
>
> `config.txt` is not used by OpenPnP. It resides on the SD card of the main controller board and is already in place when the machine ships. Do not edit, delete or reformat this SD card.

### 6.3 Back Up Your Existing Configuration (If Any)

If OpenPnP has been used on this computer before, copy the entire **.openpnp2** folder to another location (for example, `.openpnp2_backup`) before replacing any files, so you can restore it if needed.

### 6.4 Locate the .openpnp2 Folder

OpenPnP stores its configuration in a hidden folder named **.openpnp2**:

|  | Ubuntu | Windows |
| --- | --- | --- |
| Path | `~/.openpnp2` | `C:\Users\<username>\.openpnp2` |
| How to open | Open your **Home** folder → press **Ctrl + H** to show hidden files → open **.openpnp2** | Open **File Explorer** → **View** → enable **Hidden items** → open your user folder → open **.openpnp2** |

If the **.openpnp2** folder does not exist, return to Section [5](https://afarco.com/docs/openpnp-setup/import-configuration#s-5): launch OpenPnP once, let it load completely, then close it.

### 6.5 Replace the Configuration Files

![Copy the four AFARCO .xml files into the .openpnp2 folder](images/fig_folder.png)

*Figure 3.* Copy the four AFARCO .xml files into the .openpnp2 folder

1. Confirm that OpenPnP is **completely closed**.
2. In the **.openpnp2** folder, delete the four default files: `machine.xml`, `parts.xml`, `packages.xml`, `vision-settings.xml`.
3. Copy the four corresponding files supplied by AFARCO into **.openpnp2**. If asked whether to replace existing files, confirm.
4. Verify that the file sizes of the copied files match the supplied originals.
5. **Leave all other files and folders** in **.openpnp2** unchanged (`log`, `scripts`, etc.).

> [!IMPORTANT]
> **File names must be lowercase**
>
> On Ubuntu, `Machine.xml` and `machine.xml` are two different files. OpenPnP only reads the lowercase names listed in Section [6.2](https://afarco.com/docs/openpnp-setup/import-configuration#s-6-2).

On Ubuntu, you can also copy the files from the Terminal (replace `~/Downloads/AFARCO` with the folder that contains your files):

```bash
cp ~/Downloads/AFARCO/{machine,parts,packages,vision-settings}.xml ~/.openpnp2/
```

### 6.6 Verify the Configuration

1. Start OpenPnP and wait for it to load the new configuration.
2. Open the **Machine Setup** tab and confirm that the AFARCO PnP configuration is present, including **GcodeAsyncDriver** and **GcodeDriver AF FEEDER** under **Drivers**.
3. If OpenPnP starts without errors, the configuration has been imported successfully.
