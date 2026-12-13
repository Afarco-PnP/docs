# 3. The OpenPnP interface

> This page mirrors the [AFARCO documentation](https://afarco.com/docs). The website has the latest version: [afarco.com/docs/handbook/interface](https://afarco.com/docs/handbook/interface)

> [!NOTE]
> **In this chapter**
>
> - The left half of the window is the **machine** (cameras, Machine Controls), the right half is the **data** (ten tabs).
> - Operators mainly use five tabs: Job, Boards, Parts, Packages, Feeders.
> - **Blue** position buttons only capture coordinates; **red** ones move the machine.

## 3.1 The main window

The OpenPnP window is split into two halves. The left half is the **machine**: camera views and the buttons that drive the machine. The right half is the **data**: ten tabs, each managing one kind of information. The picture below was taken on the AFARCO machine with the example job `VI DU 1 - PCB DON.job.xml` open ([Chapter 9](https://afarco.com/docs/handbook/jobs-and-panels)).

![OpenPnP 2.6 main window on the AFARCO machine: menu at the top, camera BOTTOM and Machine Controls on the left, Job tab on the right with one board and its placement list, status bar and green DRO at the bottom.](images/01-man-hinh-chinh.png)

*Figure 3.1.* **Real screenshot, machine off.** Table columns were widened for readability. You can drag the divider between the two halves to give more room to the cameras or the tables; OpenPnP remembers the width next time.

1. **Menu bar:** File, Edit, View, Job, Machine, Scripts, Window, Help (table below).
2. **Cameras:** live camera images. A red X means the camera has no image yet, for example when the machine is off or the USB cable is unplugged.
3. **Machine Controls:** select tools, enable the machine, Home, jog the axes ([Chapter 4](https://afarco.com/docs/handbook/machine-operation)).
4. **Tab bar:** Job, Panels, Boards, Parts, Packages, Vision, Feeders, Machine Setup, Issues & Solutions, Log. The blue dot next to Issues & Solutions means there are items to review.
5. **Job tab toolbar:** run the job, add boards/panels, locate them ([Chapter 9](https://afarco.com/docs/handbook/jobs-and-panels)).
6. **Board/panel table:** the boards in the job and their positions on the machine.
7. **Placements toolbar** and **Search** box.
8. **Placement table** of the selected board, with a Status column telling whether each row is ready.
9. **Status bar:** OpenPnP messages, placements done out of the total, progress bar.
10. **DRO:** X, Y, Z, C coordinates of the selected tool.

## 3.2 Menu bar

![Six OpenPnP 2.6 menus opened: File, Edit, View, Job, Machine and Help.](images/02-menu.png)

*Figure 3.2.* **From left: File, Edit, View, Job, Machine, Help.** Greyed-out items are not available in the current state, for example Job › Start while the machine is off.

**Table 3.1.** OpenPnP menus

| Menu | Items | Used for |
|---|---|---|
| **File** | New Job <kbd>Ctrl+N</kbd>, Open Job… <kbd>Ctrl+O</kbd>, Open Recent Job…, Save Job <kbd>Ctrl+S</kbd>, Save Job As…, Save Configuration, Import Placements, Exit | Open and save jobs; save the machine configuration together with edited board/panel files. `Import Placements` is only enabled while a board is selected. |
| **Edit** | Undo <kbd>Ctrl+Z</kbd>, Redo <kbd>Ctrl+Shift+Z</kbd>, Add Board/Panel ›, Remove Board(s)/Panel(s), Capture Tool Location | Undo; add or remove boards/panels in the job (only enabled in the Job tab). |
| **View** | System Units ›, Selections in Tables › (Unlinked / Linked), Language › | Switch mm/inch. With `Linked`, selecting a row in one tab also selects the related rows in the other tabs. |
| **Job** | Start, Step, Stop, Reset All Placed | Run the job. Reset All Placed clears the “placed” marks so the next board can be run. |
| **Machine** | Home <kbd>Ctrl+{'`'}</kbd>, Start <kbd>Ctrl+E</kbd> | Enable the machine (Start turns into Stop while the machine is enabled), home the machine. |
| **Scripts** | Examples ›, Refresh Scripts, Open Scripts Directory, Clear Scripting Engine Pool | Run automation scripts. Rarely used by operators. |
| **Window** | Multiple Window Style, Change Appearance… | Move the cameras and Machine Controls into separate windows on a two-monitor setup; switch light/dark appearance. |
| **Help** | About, Quick Start, Setup and Calibration, User Manual, Change Log, Submit Diagnostics, Check For Updates… | Open the official documentation on the OpenPnP wiki. |

## 3.3 Ten tabs, one job each

You do not have to use all ten tabs. Operators work mainly with the five tabs shaded in the table below. The others are for whoever sets up the machine, or for troubleshooting. On screen the tabs appear in this order: Job, Panels, Boards, Parts, Packages, Vision, Feeders, Machine Setup, Issues & Solutions, Log.

**Table 3.2.** The ten tabs and when operators use them

| Tab | Contents | Operator opens it when |
|---|---|---|
| **Job** | The boards/panels in the job, their positions on the machine and every placement. Has the Start, Step and Stop buttons. | Every production run. |
| **Boards** | Board definitions: size and the original placement list imported from the PCB file. | There is a new product. |
| **Parts** | Part list: package, height, speed, vision settings. | There is a new part, or a part keeps failing to pick. |
| **Packages** | Package list: compatible nozzle tips, footprint, vision settings. | There is a new package type. |
| **Feeders** | Feeder list, the part each feeder supplies, pick location, priority and pick failures. | Every time components are loaded. |
| **Vision** | Image recognition settings: Bottom Vision for parts, Fiducial for fiducial marks. | The machine recognises something wrongly. |
| **Panels** | Panel definitions: which boards are on the sheet, where they are, the panel fiducials. | When producing in panels ([Chapter 9](https://afarco.com/docs/handbook/jobs-and-panels)). |
| **Machine Setup** | Hardware configuration tree: axes, head, nozzles, cameras, drivers, job processing. | Rarely; usually adjusted by whoever sets up the machine. |
| **Issues & Solutions** | Configuration assistant that lists problems and proposes fixes. | The machine reports a strange error, or after hardware changes. |
| **Log** | Detailed log of everything OpenPnP does. | You need to know why a job stopped. |

## 3.4 Colour code of the position buttons

In most tabs you will find camera-shaped or nozzle-shaped buttons next to the coordinate fields. The colour of the button tells you what it does:

- **Blue: capture position**: Reads the current position of the camera or nozzle and fills it into the coordinate fields. The machine does not move.
- **Red: move**: Moves the camera or nozzle to the coordinates in the fields. The machine will move, so watch your hands and any obstacles.
