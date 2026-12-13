# Backup and Restore

> This page mirrors the [AFARCO documentation](https://afarco.com/docs). The website has the latest version: [afarco.com/docs/openpnp-setup/backup-and-restore](https://afarco.com/docs/openpnp-setup/backup-and-restore)

Each time OpenPnP saves its configuration, it keeps a copy in the **backups** folder inside **.openpnp2**, one folder per save, named with the date and time. If a setting change causes a problem, you can return to an earlier working state.

![Restoring a configuration from the backups folder](images/fig_backup.png)

*Figure 30.* Restoring a configuration from the backups folder

1. Close OpenPnP completely.
2. Open **.openpnp2 → backups** (Section [6.4](https://afarco.com/docs/openpnp-setup/import-configuration#s-6-4) shows how to open the hidden folder).
3. Choose the folder from the last time the machine worked correctly.
4. Copy the files from that folder (`machine.xml`, `parts.xml`, `packages.xml`, `vision-settings.xml`) into **.openpnp2**, replacing the existing files.
5. Start OpenPnP.

> [!TIP]
>
> Before changing important settings, make your own copy of the whole **.openpnp2** folder. Keep the original AFARCO file set as a last resort: re-importing it (Section [6.5](https://afarco.com/docs/openpnp-setup/import-configuration#s-6-5)) returns the machine to its factory configuration; then repeat Sections [8](https://afarco.com/docs/openpnp-setup/serial-ports) and [10](https://afarco.com/docs/openpnp-setup/cameras).
