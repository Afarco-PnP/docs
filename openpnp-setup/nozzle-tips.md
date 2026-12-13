# Nozzles and Nozzle Tips

> This page mirrors the [AFARCO documentation](https://afarco.com/docs). The website has the latest version: [afarco.com/docs/openpnp-setup/nozzle-tips](https://afarco.com/docs/openpnp-setup/nozzle-tips)

The head carries two nozzles, **N1** and **N2**. The AFARCO PnP uses **CP45-standard** nozzle tips.

## 12.1 Factory Setup

| Nozzle | Nozzle tip | Typical components |
| --- | --- | --- |
| **N1** | **N065** | Small parts: resistors, capacitors, transistors, LEDs (0402–0805, SOT-23) |
| **N2** | **N220** | Larger parts: ICs (SOP/SOIC), diodes, electrolytic capacitors, connectors |

> [!TIP]
> **Recommended starting setup**
>
> Keep N065 on N1 and N220 on N2 while you are learning the software. This pairing covers most everyday components.

## 12.2 Nozzle Tip Sizes

![CP45 nozzle tips and typical components](images/fig_nozzles.png)

*Figure 26.* CP45 nozzle tips and typical components

| Tip | Outer / inner diameter | Typical components |
| --- | --- | --- |
| N030 | ≈ 0.3 mm opening | 0201 |
| N040 | 0.8 / 0.4 mm | 0402 |
| **N065** | 1.0 / 0.7 mm | 0402, 0603, 0805 |
| N140 | 2.0 / 1.4 mm | 1206, 1210, 1812, 2010, SOT-23, 5050 LED |
| **N220** | ≈ 2.2 mm opening | SOP/SOIC (narrow), SOJ, medium electrolytic capacitors, connectors |
| N400 | 5.0 / 4.0 mm | ICs 5–12 mm wide (QFP, QFN, PLCC) |

**N140** and **N220** cover a similar range of parts. The machine is configured with N220, so use N220 where the table lists N140.

In OpenPnP, each nozzle tip is named **number-nozzle-size**. For example, `1-N1-065` is tip 1, used on nozzle N1, size N065. The machine is configured with N065, N220 and N400 for each nozzle; the **Loaded?** column shows which tip is currently fitted.

![Nozzle N1 → Nozzle Tips tab: compatible tips and the loaded tip](images/fig_tips.png)

*Figure 27.* Nozzle N1 → Nozzle Tips tab: compatible tips and the loaded tip

## 12.3 Manual Nozzle Tip Change

The 6-position nozzle station supports automatic tip changes, but the machine is delivered configured for **manual** tip changes, with the automatic tool changer disabled. When a job needs a different tip, OpenPnP moves the head to the **Manual Change Location** and pauses. Change the tip by hand, then confirm in OpenPnP to continue.

![Nozzle N1 → Tool Changer tab: automatic change off, manual change on](images/fig_toolchanger.png)

*Figure 28.* Nozzle N1 → Tool Changer tab: automatic change off, manual change on

> [!NOTE]
> **Our recommendation**
>
> Most jobs can be completed with two fixed tips — N065 on N1 and N220 on N2 — so tip changes are rarely needed.
>
> Automatic tip changing is available in OpenPnP, but its setup is delicate and a mistake can damage tips or the head. Consider it only once you are comfortable with the software, and contact AFARCO support before enabling it.
