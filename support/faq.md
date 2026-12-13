# Hardware and support FAQ

> This page mirrors the [AFARCO documentation](https://afarco.com/docs). The website has the latest version: [afarco.com/docs/support/faq](https://afarco.com/docs/support/faq)

Answers to common technical and commissioning questions about AFARCO machines and feeders.

## Which operating systems are supported?

OpenPnP 2.6 runs on **Ubuntu Linux 22.04 LTS or later** (recommended; 24.04 LTS preferred) and on **Windows 10/11, 64-bit**. Both work with the AFARCO machine configuration. See [Computer requirements](https://afarco.com/docs/getting-started/computer-requirements).

## How many USB ports does the computer need?

At least three. The two cameras each need their own port; the controller (USB MAIN) and the feeder bus (USB RS485) can share a third port through a USB hub. With four ports, plug every cable in directly.

## What is the smallest component the AFARCO PnP V3.4 can place?

The V3.4 places **0201 passives**, ICs with **0.4 mm lead pitch** and **BGAs with 0.5 mm pitch**, up to **32 × 32 mm** and **20 mm** high. See [Technical specifications](https://afarco.com/docs/reference/technical-specs).

## Does the machine change nozzle tips automatically?

The 6-position nozzle station supports automatic tip changes, but every machine is delivered set up for **manual** tip changes, with the automatic tool changer disabled. See [Nozzles and nozzle tips](https://afarco.com/docs/openpnp-setup/nozzle-tips).

## Why is the Recycle button greyed out?

The AF Feeder cannot take parts back, so Recycle is not supported. Use **Discard** to drop a part from the nozzle.

## What pick height should a feeder have?

The pick Z of every slot is set at the factory. Values such as −30 or −33 mm are only a reference: every machine differs slightly, so check the pick Z on your machine and adjust it if picks fail.

## How does remote setup support work?

Contact our engineers on **WhatsApp (+84 989 941 355)** or at **contact.afarco@gmail.com**. We schedule a session and connect remotely to help with OpenPnP, calibration and your first job. See [Remote setup support](https://afarco.com/docs/support/remote-setup).

## How are machines shipped?

Machines ship worldwide as pre-built modules in one carton (75 × 65 × 25 cm, about 25 kg) to keep the shipping volume small and prevent transport damage. Assembly takes about 20 minutes: follow the [3D Assembly Guide](https://afarco.com/docs/assembly-guide).
