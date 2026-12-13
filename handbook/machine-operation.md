# 4. Basic machine operation

> This page mirrors the [AFARCO documentation](https://afarco.com/docs). The website has the latest version: [afarco.com/docs/handbook/machine-operation](https://afarco.com/docs/handbook/machine-operation)

> [!NOTE]
> **In this chapter**
>
> - Every shift: power on → `Machine › Start` → **Home** → check the cameras → open the job.
> - Always select the right nozzle before lowering Z; jog with small steps and low speed while learning.
> - The DRO shows the coordinates of the **selected tool**; <kbd>Shift</kbd> + click on the camera image to centre quickly.

## 4.1 Start-up for every shift

1. **Switch on the machine**
   The AF Feeders light up their LED displays and show their addresses.
2. **Enable the machine in OpenPnP**
   Press the power button in Machine Controls, or `Machine › Start` (<kbd>Ctrl+E</kbd>). OpenPnP connects to the controller board and to the feeder bus (driver AF FEEDER) at the same time. If it reports a COM port error, check the USB cables of the controller board and of the USB–RS485 adapter.
3. **Home**
   Press Home (<kbd>Ctrl+{'`'}</kbd>) and wait until the machine has finished homing. The Home button turns from yellow to black.
4. **Check the cameras**
   The red X in the Cameras panel must disappear. If the image is dark, turn on LED TOP or LED BOT in the Actuators tab.
5. **Open the job**
   `File › Open Recent Job…` to reopen the job you were working on.

> [!WARNING]
> **Always home again**
>
> Home every time the machine is enabled, after an emergency stop, or when the motors were de-energised while the machine was idle. Until the machine is homed, its coordinates cannot be trusted and parts will be placed off position.

## 4.2 The Machine Controls panel

Machine Controls is where you drive the machine by hand: enable it, Home, move the head to look at something, lower a nozzle to touch it, then capture the coordinates. Almost every job preparation task starts here.

![Machine Controls panel, Jog tab: the tool selector shows Nozzle N1 with tip 1-N1-065, Home button, green power button, X/Y arrow pad, Z column, C rotation row, Distance and Speed sliders, two positioning buttons on the right.](images/03-jog.png)

*Figure 4.1.* **Jog tab with the machine off.** While getting used to it, keep Distance at 1 or 10 mm and Speed low. A 100 mm step can easily crash into something.

1. **The selected tool.** Here it is `Nozzle: N1 - 1-N1-065 (Head: H1)`: nozzle N1 with tip 1-N1-065 fitted. The jog buttons and the DRO always apply to this tool.
2. **Tabs:** Jog, Special, Actuators, Safety.
3. **Home.** Greyed out: machine off. Yellow: not homed. Black: homed, press to home again.
4. **Power button** (<kbd>Ctrl+E</kbd>): connect and enable the machine. Must be on before anything else.
5. **X/Y:** arrows move the head. The **P** button in the middle parks the head.
6. **Z:** raise and lower the nozzle. The **P** button raises Z to the park height.
7. **C:** rotate the nozzle either way; **P** returns it to the park angle.
8. **Distance:** how far each press moves: 0.01 to 100 mm (or degrees). Hold <kbd>Shift</kbd> while pressing to make the step 100 times smaller.
9. **Speed:** jog speed, as a percentage of maximum speed.
10. **Two positioning buttons.** Top: move the selected tool (nozzle) to where the camera is looking. Bottom: move the camera to where the tool is.

> [!WARNING]
> **On the AFARCO machine: the two nozzles share the Z axis**
>
> N1 and N2 share one Z motor through a belt: when you jog Z for the selected nozzle, the other nozzle moves the opposite way. Always select the correct nozzle before lowering onto a board or a feeder. The Z value on the DRO belongs to the selected nozzle.

### 4.2.1 Selecting tools and cameras

![Top: the tool list with Nozzle N1 carrying 1-N1-065, Nozzle N2 carrying 5-N2-220, Camera TOP, Actuators VC1, VC2, PUMP. Bottom: the camera list with Show None, Show All Horizontal, Show All Vertical, Camera TOP, Camera BOTTOM.](images/03c-chon-cong-cu.png)

*Figure 4.2.* **Top: the tool selector. Bottom: the camera selector at the top of the Cameras panel.** The name in brackets is the tip currently fitted: N1 carries 1-N1-065, N2 carries 5-N2-220. In the camera selector, `Show All Horizontal` or `Show All Vertical` shows TOP and BOTTOM at the same time.

### 4.2.2 The Special, Actuators and Safety tabs

![Three tabs: Special with Head Safe Z, Discard, Recycle; Actuators with LED TOP, LED BOT, PUMP, FAN, AF FEEDER, H1:VC1, H1:VC2, H1:PUMP; Safety with the Board Protection box ticked.](images/03b-jog-tabs.png)

*Figure 4.3.* **Special, Actuators, Safety.** Buttons are greyed out because the machine is off.

**Table 4.1.** The Special, Actuators and Safety tabs

| Tab | Contents |
|---|---|
| **Special** | `Head Safe Z` raises every tool to the safe height. `Discard` drops the part on the nozzle into the discard location (since 2.6 this button always performs the discard, even if OpenPnP thinks the nozzle is empty). `Recycle` returns the part to its feeder; with the AF Feeder this button cannot be used because the feeder does not have `Recycle supported` enabled, so use Discard. |
| **Actuators** | One button per actuator; press it to open an on/off dialog: `LED TOP`, `LED BOT` (the two camera lights), `PUMP` (pump), `FAN` (fan), `AF FEEDER` (send a feed command to a feeder address), and the vacuum valves `H1:VC1`, `H1:VC2` and `H1:PUMP` on the head. |
| **Safety** | `Board Protection`: blocks moves that could crash into the board. Keep it on at all times. |

## 4.3 DRO: reading coordinates

The DRO is the green box at the right end of the status bar. It shows the position of the selected tool, for example `X:-21.953 Y:-54.446 Z:0.000 C:0.000`. On the AFARCO machine X and Y are usually negative; that comes from how the machine is configured and is not an error. These are the coordinates of the tool itself (with the nozzle or camera offset from the head added), so at the same head position, selecting N1 and selecting the camera give two different sets of numbers.

Left-click the DRO to set a temporary zero, handy for measuring distances on the board; click again to return to machine coordinates. Right-click to copy the coordinates.

## 4.4 Working with the camera image

- **Right-click the image:** choose the reticle. Crosshair is the easiest one to start with.
- **Hold Shift and left-click a point in the image:** the machine moves to bring that point to the image centre. This is the fastest way to centre precisely on a pad or a fiducial.
- **Scroll the mouse wheel over the image:** zoom the camera image in and out.

Keyboard shortcuts for jogging are listed in the [Appendix A](https://afarco.com/docs/handbook/keyboard-shortcuts). Since OpenPnP 2.6, machine-motion shortcuts are blocked while the cursor is in a text field, so typing never moves the machine.
