# AFARCO PnP V3.4 machine overview

> This page mirrors the [AFARCO documentation](https://afarco.com/docs). The website has the latest version: [afarco.com/docs/getting-started/machine-overview](https://afarco.com/docs/getting-started/machine-overview)

The AFARCO PnP V3.4 is a desktop SMT pick-and-place machine: a precision instrument that bridges the gap between prototyping and production, right on your workbench.

![AFARCO PnP V3.4 desktop pick-and-place machine](images/hero.jpg)

- **2 heads**: Dual nozzles, independent Z
- **40 feeders**: Automatic AF Feeder slots
- **2,200 CPH**: Vision off · 1,600 CPH vision on
- **0201**: Smallest part · 0.4 mm lead pitch
- **±0.05 mm**: Placement repeatability
- **290 × 540**: Max. PCB size (mm)

## Built for small-batch production

- **CNC-machined aluminum frame and motion system.** Precision CNC-machined 6061 aluminum for zero flex and consistent accuracy over years of operation.
- **Built for fine-pitch parts.** From 0201 passives to fine-pitch ICs with 0.4 mm lead pitch and BGAs with 0.5 mm pitch.
- **Dual-nozzle efficiency.** Two placement heads with independent Z-axis control and ±360° rotation for a higher placement rate.
- **40 automatic feeder slots.** 20 front and 20 rear AF Feeder slots for high-mix assembly without retooling between jobs.
- **Advanced vision.** HD top and bottom cameras for real-time component alignment and footprint inspection.
- **Extended PCB support.** A 290 × 540 mm work area takes long boards, ideal for LED lighting and industrial backplanes.
- **Reliable motion control.** Industrial linear guideways and motors deliver ±0.05 mm placement repeatability.
- **Open ecosystem.** Runs native OpenPnP: full control of your workflow, no proprietary lock-in, community updates.

**Ideal for:** prototyping and R&D · small-batch production · high-mix assembly · LED lighting boards · industrial backplanes.

## What is new in V3.4

Four targeted upgrades make the V3.4 roomier, faster and easier to live with, on the same proven AFARCO platform.

1. **Larger working area**
   The maximum PCB size grows from 280 × 540 mm to 290 × 540 mm, giving more room for long and wide boards.
2. **Under-table control box, cleaner wiring**
   The control box now mounts directly beneath the worktable, which saves bench space and keeps the wiring short and tidy.
3. **Lighter X and Z axes**
   Less moving mass on the X and Z axes means higher acceleration and lower inertia, for faster and more stable placement.
4. **New-style PCB clamp**
   A redesigned, space-saving PCB clamp makes loading and fixing boards quicker between jobs.

![Control box and power supply mounted under the worktable](images/ctrlbox.jpg)

**Under-table control box.** The control box and the power supply sit beneath the worktable.

![Lightweight Z-axis assembly on the X carriage](images/zaxis.jpg)

**Lighter Z axis.** The lightweight Z-axis assembly on the X carriage carries nozzles N1 and N2.

![New PCB clamp holding the AFARCO demo board](images/clamp.jpg)

**New PCB clamp,** here holding the AFARCO Demoboard.

## Control, vision and software

![Underside of the AFARCO PnP V3.4](images/underside.jpg)

**Underside view:** control box and Mean Well power supply mounted beneath the worktable, AF Feeder bases front and rear.

### Motion control and electronics

- LPC1769 MCU: 120 MHz, 512 KB Flash, 64 KB SRAM, running the proven Smoothie platform.
- TB6600 stepper drivers for fast, powerful axis movement.
- Detachable control box under the worktable, easy to service or replace.
- Mean Well LRS-350-24 power supply with a 115 V / 230 V input switch for US, EU, UK, AU and other mains.
- 24 W vacuum pump reaching −85 kPa, powerful and quiet.

### Vision and software

- HD top camera on the head for fiducials, feeder pick points and footprint inspection.
- HD bottom camera for real-time component alignment before placement.
- Native OpenPnP 2.6, which always receives the latest updates from the OpenPnP community.
- Supplied with AFARCO’s ready-to-use, machine-specific OpenPnP configuration.
- AF Feeders are driven directly from OpenPnP over RS485.

## 6-position nozzle station

![Six-position nozzle station](images/nozzle.jpg)

The nozzle station holds 6 Samsung CP45 nozzle tips, 3 on the left and 3 on the right, for automatic tip changes during a job. Nozzle positions are set in OpenPnP, so the station can be mounted anywhere on the worktable.

> [!IMPORTANT]
> **Delivered for manual tip changes**
>
> Automatic tip changing is a feature of the machine, but every machine is delivered configured for **manual** tip changes, with the automatic tool changer disabled. See [Nozzles and nozzle tips](https://afarco.com/docs/openpnp-setup/nozzle-tips) and [Changing the tip on N1 or N2](https://afarco.com/docs/handbook/parts-and-packages#s-6-3-1).

> [!NOTE]
> **Magnets not included**
>
> The six disc magnets of the station (Ø10 × 2 mm, Ø3 mm hole) are not included because of shipping restrictions on magnetic items. Please source them locally.

## Next steps

- **[What’s in the box](https://afarco.com/docs/getting-started/whats-in-the-box)** (Getting started): The modules in the carton and what you provide.
- **[3D Assembly Guide](https://afarco.com/docs/assembly-guide)** (Assembly): Ten steps, about 20 minutes, animated in 3D.
- **[Technical specifications](https://afarco.com/docs/reference/technical-specs)** (Reference): Every figure of the V3.4 in one table.
