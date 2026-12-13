# Troubleshooting

> This page mirrors the [AFARCO documentation](https://afarco.com/docs). The website has the latest version: [afarco.com/docs/openpnp-setup/troubleshooting](https://afarco.com/docs/openpnp-setup/troubleshooting)

| Symptom | Likely Cause | Corrective Action |
| --- | --- | --- |
| OpenPnP does not start when its icon is clicked (Ubuntu) | Java is not installed | Install Java as described in Section [3.1.2](https://afarco.com/docs/openpnp-setup/install-openpnp#s-3-1-2) |
| Port list is empty or a port is missing | Machine not powered on or USB cable loose; FT232RL driver missing (Windows) | Check power and cables; install the driver (Section [4.2.1](https://afarco.com/docs/openpnp-setup/usb-serial-ports#s-4-2-1)); check `ls /dev/tty*` or Device Manager |
| “Permission denied” when opening a port (Ubuntu) | User not in the dialout group, or computer not restarted | Repeat Section [4.1.1](https://afarco.com/docs/openpnp-setup/usb-serial-ports#s-4-1-1) and restart the computer |
| Error dialog after clicking Power (“IO Error on reading…”, “timeout waiting for response…”) | Wrong or missing port, ports swapped between the drivers, machine not powered, or port in use by another program | Follow the table in Section [9.1](https://afarco.com/docs/openpnp-setup/connect-and-home#s-9-1); reselect the ports per Section [8](https://afarco.com/docs/openpnp-setup/serial-ports), click Apply, restart OpenPnP |
| Port disappears or its number changes | USB cable unplugged while OpenPnP was running | Close OpenPnP, reconnect the cable, restart OpenPnP; if the problem persists, restart the computer |
| AFARCO configuration does not appear | Files copied while OpenPnP was open, or wrong file name/location | Close OpenPnP completely and repeat Section [6.5](https://afarco.com/docs/openpnp-setup/import-configuration#s-6-5) |
| An M119 value does not change when the sensor is triggered | Sensor cable or connector loose, or sensor faulty | Do not home. Check the cable and connector; contact AFARCO support |
| An axis does not stop at its sensor during homing | Sensor not working, or axis started too close to its end | Switch off the machine; repeat Sections [9.2](https://afarco.com/docs/openpnp-setup/connect-and-home#s-9-2) and [9.3](https://afarco.com/docs/openpnp-setup/connect-and-home#s-9-3) |
| Camera view shows a red X / no image | Cable not connected, both cameras set to the same device, or laptop webcam selected | Repeat Section [10.1](https://afarco.com/docs/openpnp-setup/cameras#s-10-1) |
| Camera image too dark or too bright | Image settings or room lighting | Check the values in Section [10.2](https://afarco.com/docs/openpnp-setup/cameras#s-10-2); adjust Exposure and Brightness slightly |
| Fiducial homing fails | TOP camera image unclear, or fiducial dirty | Check the TOP camera (Section [10](https://afarco.com/docs/openpnp-setup/cameras)); clean the fiducial; set Homing Method back to None and contact AFARCO support |
| Feeder does not advance on Test feed | AF FEEDER port not selected, feeder not seated, feeder address (AD) does not match the feeder number | Check Section [8](https://afarco.com/docs/openpnp-setup/serial-ports), reseat the feeder, check the address on the feeder display and the Actuator Value |
| Two feeders advance at the same time | Two feeders have the same address | Change the address (AD) of one of them |
