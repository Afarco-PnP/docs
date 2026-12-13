# 7. Feeders: the AF Feeder and other types

> This page mirrors the [AFARCO documentation](https://afarco.com/docs). The website has the latest version: [afarco.com/docs/handbook/feeders](https://afarco.com/docs/handbook/feeders)

> [!NOTE]
> **In this chapter**
>
> - The feeder number in OpenPnP must **equal the AD address** on the AF Feeder; set the address to the slot number.
> - Never give two feeders the same address; always leave feeders on their main screen when running.
> - Load a new reel with the 10 steps in section [7.5](https://afarco.com/docs/handbook/feeders#s-7-5) and test Feed and Pick before running a job.

A feeder tells OpenPnP where to get a component and how to get the next one. Each feeder supplies exactly one part. If a part in the job has no enabled feeder, that placement shows **Missing Feeder**.

The AFARCO PnP uses the **AF Feeder**: an electric feeder that advances the tape and peels the cover film by itself, in three sizes, AF8, AF12 and AF16, for 8, 12 and 16 mm tape. The machine has 40 slots, 20 at the front and 20 at the rear. An AF8 takes one slot, AF12 and AF16 take two.

## 7.1 How OpenPnP commands the AF Feeder

![Path of a feed command: feeder 5 in OpenPnP uses the AF FEEDER actuator with value 5, the AF FEEDER driver sends command M5 through the USB-to-RS485 adapter, every feeder on the bus receives it but only the feeder with address 05 advances the tape and peels the cover, then reports OK and the nozzle picks at the stored location of feeder 5.](images/diagrams/dg04_en.png)

*Figure 7.1.* **The feeder number in OpenPnP must match the AD address set on the feeder.** OpenPnP does not know which slot a feeder is in. It only sends an M command with the address number onto the RS485 bus, and whichever feeder has that address runs. The pick location (Location) is stored per feeder in OpenPnP, so the AF Feeder must be in the slot whose location was recorded.

## 7.2 Convention: address equals slot number

The AFARCO configuration comes with feeders named “1” to “40”. Each feeder’s Actuator Value equals its name, and its Location is recorded for the matching slot (adjacent slots are 23 mm apart in X). The simplest approach is to **set the AF Feeder’s AD address to the number of the slot you plug it into**. Then feeder 7 in OpenPnP is slot 7 and address 07, and you hardly ever need to adjust the pick location.

AF12 and AF16 take two slots: use one of the two slot numbers as the address, then adjust that feeder’s Location to the actual pick window.

> [!IMPORTANT]
> **No duplicate addresses**
>
> Two feeders with the same address both advance on a command, dropping parts and losing step. Before every run, check that every feeder on the machine has a different address.

## 7.3 Settings on the AF Feeder panel

The front of the feeder has three buttons, `UP`, `DOWN`, `MODE`, and a 7-segment LED display. At power-up the display shows the feeder’s address.

**Table 7.1.** AF Feeder settings

| Item | Meaning | Recommended setting |
|---|---|---|
| **AD** | RS485 address, 01 to 99. | The number of the slot the feeder is in. |
| **St** | How far the tape advances per feed, in mm: 2, 4, 8, 12, 16 or 24. | The spacing between parts on the tape: 4 mm for most 0603, 0805, 1206 and SOT-23 parts on 8 mm tape; 2 mm for 0402. |
| **PE** | Cover peel time. Actual time (ms) = PE × 10. Default 5. | Increase if the cover does not peel in time; reduce if the film is pulled too tight. |
| **Rt** | 0: report OK as soon as the motor starts. 1: report OK once advancing and peeling have finished. | Keep 1, so the machine never picks while the tape is still moving. |

1. **Enter the menu**
   Hold `MODE` for 5 seconds.
2. **Select an item and change its value**
   Press `MODE` to step through AD → St → PE → Rt. Use `UP` and `DOWN` to change the value.
3. **Save and exit**
   Hold `MODE` for 5 seconds. The display returns to the address.

Manual test on the main screen: press `UP` to advance the tape 2 mm, press `DOWN` to advance exactly one St step.

> [!IMPORTANT]
> **Always leave the feeder on its main screen**
>
> The AF Feeder only accepts commands from OpenPnP while on its main screen, i.e. while showing its address. If a feeder is still in the settings menu, it will not move when the job calls it.

## 7.4 Feeders tab

![Feeders tab on the AFARCO machine: a table of feeders named 1 to 21 of type ReferenceAutoFeeder with columns Name, Part, Type, Priority, Faults, Enabled, Feed; feeder 1 selected, with its configuration below: Part R0603-1K, Feed Retry Count 3, Pick Retry Count 0, Pick Location X -481.472 Y -516.018 Z -30, Feed actuator AF FEEDER with Actuator Value 1.000 and a Test feed button.](images/07-feeders.png)

*Figure 7.2.* **Screenshot of the Feeders tab on the machine.** Feeder 1 is disabled, feeder 4 is enabled, and both supply `R0603-1K`. After editing any field in the configuration section, press `Apply` at the bottom.

1. **Toolbar:** new feeder, delete feeder, **Pick** (feed then test-pick), **Feed** (feed only, no pick), move the camera to the pick location, move the nozzle to the pick location.
2. **Search:** type a slot number or part name to filter quickly.
3. **Priority, Faults** (new in 2.6). Priority Low/Normal/High: when several feeders supply the same part, the machine uses the higher-priority feeder first, and among equals the nearest one. Faults records the feeder’s recent pick failures.
4. **Enabled:** switch the feeder on or off right in the table. A greyed-out box means the feeder has no valid part.
5. **General Settings:** the part the feeder supplies, the number of feed retries (Feed Retry Count) and pick retries (Pick Retry Count) on error.
6. **Pick Location:** X, Y, Z and angle at the pick window. The four buttons on the right follow the colour code in section [3.4](https://afarco.com/docs/handbook/interface#s-3-4): the two red ones move the camera or the nozzle to the pick location; the two blue ones capture the current camera or nozzle position into the fields.
7. **Actuators:** `Feed` is the `AF FEEDER` actuator, `Actuator Value` is the feeder address (1.000 means address 01). `Test feed` sends one test feed command.

![End of the feeder configuration: Move before feed ticked, Recycle supported unticked.](images/07b-feeder-cuoi.png)

*Figure 7.3.* **End of the configuration section (scroll down).** `Move before feed`: the head moves to the pick location first, then issues the feed command. `Recycle supported` is left unticked because the AF Feeder cannot take parts back; that is why the Recycle button is always greyed out.

> [!IMPORTANT]
> **Feeders that disable themselves during a job**
>
> Since OpenPnP 2.6 each feeder counts its pick results. With the machine’s settings, 3 failures out of the last 6 picks make OpenPnP untick that feeder’s Enabled box automatically. Fix the cause (jammed tape, offset location…), then tick Enabled again.

## 7.5 Loading a new reel

1. **Choose the feeder by tape width**
   AF8 for 8 mm tape, AF12 for 12 mm, AF16 for 16 mm.
2. **Mount the reel and thread the tape**
   Mount the reel, thread the tape and attach the cover film to the peeling mechanism as described in the instructions supplied with the AF Feeder.
3. **Set the address and pitch**
   Enter the menu: AD equal to the slot it will go into, St equal to the tape pitch. Save and return to the main screen.
4. **Bring the first component to the pick window**
   Press `UP` a few times until the first component sits in the pick window and the cover film has been peeled past it.
5. **Insert into the slot**
   Plug the feeder into the correct slot and check that the RS485 cable is firmly connected.
6. **Assign the part in OpenPnP**
   In the Feeders tab, type the slot number in Search (for example 7) and select that row. In the configuration section choose the part in the `Part` field, check that Feed is `AF FEEDER` and that the Actuator Value equals the address, and press `Apply`. Tick the `Enabled` box in the table.
7. **Test feed**
   Press `Test feed` (or the Feed button on the toolbar). The feeder must advance one step. If nothing happens, see [Table 10.1](https://afarco.com/docs/handbook/running-jobs#tbl-10-1) in section [10.4](https://afarco.com/docs/handbook/running-jobs#s-10-4).
8. **Check the pick location**
   Press the button that moves the camera to the pick location. The crosshair must sit in the middle of the component. If it is off, jog the camera to the centre of the component, press the capture-camera-position button (blue) under Pick Location, then `Apply`. The pick Z of each slot was set at the factory. Values such as −30 or −33 mm are only a reference: every machine differs slightly, so check the pick Z on your machine and adjust it if picks fail.
9. **Test Pick**
   Press `Pick`. The nozzle must pick and hold the component. Drop it with `Discard` in the Special tab.
10. **Save**
   `File › Save Configuration`.

> [!IMPORTANT]
> **When you remove a feeder**
>
> Do not delete the feeder in OpenPnP: it holds the pick location of that slot. Just untick Enabled. Slots without a feeder may carry a placeholder part (for example `FIDUCIAL-1X2-FIDUCIAL1X2`) and stay disabled; do not enable them until a feeder is fitted.

## 7.6 Other feeder types on the machine

**Table 7.2.** Feeder types used on the AFARCO machine

| Type in OpenPnP | Used for |
|---|---|
| **ReferenceAutoFeeder** | AF Feeders in the 40 slots. Already created, you only assign the part. |
| **ReferenceStripFeeder** | Short cut tape strips on the strip tray, for parts used in small quantities. |
| **ReferenceTrayFeeder** | IC trays or trays of large components. |
| **ReferenceTubeFeeder** | Components supplied in tubes. The current configuration has one feeder of this type. |

OpenPnP has many other feeder types (DragFeeder, PushPullFeeder, BlindsFeeder, PhotonFeeder…) but they are not used on the AFARCO machine.

### 7.6.1 Cut tape strips (ReferenceStripFeeder)

![An 8 mm tape strip seen from above: the row of sprocket holes at the top, the row of component pockets below. Reference Hole at the start of the strip next to the first component, Last Hole at the end of the strip. Part Pitch is the spacing between two components, 4 mm. The machine picks in order from the Reference end towards the Last Hole.](images/diagrams/dg05_en.png)

*Figure 7.4.* **An 8 mm tape strip seen from above.** OpenPnP uses two sprocket holes as references: the Reference Hole at the start of the strip, next to the first component, and the Last Hole far towards the end of the strip to work out the strip’s direction. From these two holes plus Tape Width and Part Pitch, the machine calculates the position of every component.

1. **Fix the tape and create the feeder**
   Lay the strip straight and peel the cover. Feeders tab › `+` › `ReferenceStripFeeder` › `Accept`, then choose the Part.
2. **Enter the tape parameters**
   `Tape Width` and `Part Pitch` (4 mm for 0603/0805 on 8 mm tape, 2 mm for 0402).
3. **Only the two reference holes**
   Jog the camera to the centre of the Reference Hole and press the blue capture button; do the same for the Last Hole. Or try `Auto Setup`.
4. **Set Z and angle**
   Lower the nozzle until it just touches the top of a component and capture Z. `Rotation in Tape` is the component’s angle relative to the tape direction.
5. **Test and save**
   Tick Enabled, press Feed then Pick, Discard the component, then `File › Save Configuration`.

> [!TIP]
> **When picks fail**
>
> The most common cause is a feeder Z set too high, so the tip does not seal. Lower Z in 0.1 mm steps and try again. If the machine reports `Unable to locate reference hole`, check the lighting, which end of the strip is the Reference end, and whether the tape is dirty.

### 7.6.2 Tray feeder (ReferenceTrayFeeder)

For a `ReferenceTrayFeeder` you only need the location of the first pocket, the pocket spacing in X and Y, and the number of rows and columns. The machine picks pocket by pocket. When the tray is empty, load a new tray and reset the `Feed Count` counter to 0.
