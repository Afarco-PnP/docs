# AF Feeder V2

> This page mirrors the [AFARCO documentation](https://afarco.com/docs). The website has the latest version: [afarco.com/docs/reference/af-feeder-v2](https://afarco.com/docs/reference/af-feeder-v2)

The **AF Feeder V2** is the fully automatic electric tape feeder of the AFARCO PnP. It advances the tape and peels the cover film by itself, on a command that OpenPnP sends over the RS485 bus.

![Row of AF Feeder V2 units](images/feeder.jpg)

- Simple operation from OpenPnP over RS485.
- Quick-release structure: fast to install and remove, saving time every day.
- CNC-machined aluminum alloy body for precise part positions.
- Handles parts down to 0201; the compression mechanism works with both paper and plastic tape.
- Intelligent control board with an optical sensor and a precise position-control algorithm.

- **40 slots**: 1–20 front · 21–40 rear
- **8 / 12 / 16 mm**: Supported tape widths
- **RS485**: Feeder bus, driven by OpenPnP

## Sizes and slots

| Feeder | Tape width | Slots taken |
|---|---|---|
| **AF8** | 8 mm | 1 |
| **AF12** | 12 mm | 2 |
| **AF16** | 16 mm | 2 |

The machine also takes strip feeders for cut tape and tray feeders. See [Feeders](https://afarco.com/docs/handbook/feeders#s-7-6) in the handbook.

## How OpenPnP drives the feeder

OpenPnP does not know which slot a feeder is in. It sends a feed command with an address onto the RS485 bus, and only the feeder with that address advances. The AFARCO configuration names its feeders “1” to “40”, so the simplest rule is: **set each feeder’s address to the number of its slot.**

> [!IMPORTANT]
> **No duplicate addresses**
>
> Two feeders with the same address both advance on a command, dropping parts and losing step. Before every run, check that every feeder on the machine has a different address.

## Settings on the feeder

The front of the feeder has three buttons, `UP`, `DOWN` and `MODE`, and a 7-segment LED display. At power-up the display shows the feeder’s address. Hold `MODE` for 5 seconds to enter the menu.

| Setting | Meaning | Recommended |
|---|---|---|
| **AD** | RS485 address, 01 to 99 | The number of the slot the feeder is in |
| **St** | Tape advance per feed, in mm: 2, 4, 8, 12, 16 or 24 | The part spacing on the tape: 4 mm for most 0603, 0805, 1206 and SOT-23 parts on 8 mm tape; 2 mm for 0402 |
| **PE** | Cover peel time; actual time (ms) = PE × 10. Default 5 | Increase if the cover does not peel in time; reduce if the film is pulled too tight |
| **Rt** | 0: report OK as soon as the motor starts. 1: report OK once advancing and peeling have finished | Keep 1, so the machine never picks while the tape is still moving |

> [!NOTE]
> **Recycle is not supported**
>
> The AF Feeder cannot take parts back. In OpenPnP, `Recycle supported` stays unticked and the **Recycle** button of Machine Controls is greyed out: to drop a part from the nozzle, use **Discard**.

## Pick height

The pick location of every slot, including its Z, was set at the factory. Values such as −30 or −33 mm are only a reference: every machine differs slightly, so check the pick Z on your machine and adjust it if picks fail.

## Guides

- **[AF Feeder setup](https://afarco.com/docs/openpnp-setup/af-feeders)** (OpenPnP setup · 13): Check the feeder bus and test the first feed and pick.
- **[Feeders](https://afarco.com/docs/handbook/feeders)** (Handbook · 7): Settings, loading a new reel, strip and tray feeders.
- **[Set up the AF Feeders](https://afarco.com/docs/first-job/af-feeders)** (First job · E): Assign parts, teach the pick, test pick and vision.

- [AF Feeder V2 brochure](https://afarco.com/brochure-af-feeder-v2.pdf): Feeder sizes, features and specifications (PDF, 1.2 MB)
