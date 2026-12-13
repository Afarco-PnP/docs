# AF Feeder Setup

> This page mirrors the [AFARCO documentation](https://afarco.com/docs). The website has the latest version: [afarco.com/docs/openpnp-setup/af-feeders](https://afarco.com/docs/openpnp-setup/af-feeders)

The machine has **40 feeder slots**: 20 at the front and 20 at the rear. An AF8 feeder occupies one slot; AF12 and AF16 feeders occupy two. Each AF Feeder has an **address (AD)** shown on its LED display, set to the number of the slot it is mounted in.

In the **Feeders** tab, each slot has a **ReferenceAutoFeeder** entry with the same number (1–40). It is advanced by the **AF FEEDER** actuator, and the **Actuator Value** is the address of the physical feeder (feeder 1 = `1.000`). Pick locations for the slots were set at the factory. The pick Z is a reference value: every machine differs slightly, so check it on your machine and adjust it if picks fail.

1. Mount the AF Feeder in its slot and load the component tape.
2. Check the address on the feeder's LED display: it must match the slot number, and no two feeders may share the same address.
3. Open the **Feeders** tab and select the feeder entry with the same number.
4. Under **Part**, select the component loaded in the feeder, and make sure **Enabled** is ticked.
5. Click **Test feed**. The tape should advance by one pocket.
6. Check the **Pick Location**: click the button that positions the camera at the pick location. The component pocket should be centered on the crosshair. If it is not, jog the camera to the pocket center, click **Capture camera location**, then click **Apply**.

![Feeders tab: (1) Feeders, (2) feeder list, (3) Part, (4) Pick Location, (5) Feed actuator and Test feed](images/fig_feeder.png)

*Figure 29.* Feeders tab: (1) Feeders, (2) feeder list, (3) Part, (4) Pick Location, (5) Feed actuator and Test feed

> [!NOTE]
>
> For a slot without a preset pick location, set it as in step 6 and use the same **Z** value as a preset slot.
>
> The feeder's own settings — address (AD), step (St), peel (PE) and Rt — are changed from its LED menu. See [**Part 2: Operation Handbook**](https://afarco.com/docs/handbook).
