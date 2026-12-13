# Appendix C — Configuration files and backup

> This page mirrors the [AFARCO documentation](https://afarco.com/docs). The website has the latest version: [afarco.com/docs/handbook/configuration-files](https://afarco.com/docs/handbook/configuration-files)

**Table C.1.** OpenPnP configuration files

| File | Contents | Saved with |
|---|---|---|
| **`*.job.xml`** | Job: the boards/panels and their positions on the machine. | File › Save Job |
| **`*.board.xml`** | Board: size and placements. | File › Save Configuration, answer Yes when asked |
| **`*.panel.xml`** | Panel: which board is where, the sheet fiducials. | File › Save Configuration, answer Yes when asked |
| **`machine.xml`** | Hardware, nozzles, cameras, feeders. | File › Save Configuration |
| **`parts.xml · packages.xml`** | Part and package lists. | File › Save Configuration |

> [!IMPORTANT]
> **Backup**
>
> Before trying anything new in Machine Setup, copy the whole `.openpnp2` folder somewhere else. If anything breaks, just copy it back and the machine returns to how it was.
