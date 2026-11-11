# Binding the Sensor to the Coordinator

> To bind the sensor, the Raspberry Pi needs to either run the supplied ready to flash image or must have been setup like (setup the pi manually)

We need to visit the Zigbee2mqtt dashboard at `<hostname-of-pi>:8080`, for the supplied image, this is found at: http://energyleaf-base:8080.
1) set the coordinator in Join mode before powering the sensor:
	![](https://github.com/energyleaf/energyleaf/wiki/images/z2m_start_binding.png|350)
2) power the sensor by plugging it into a USB power source
3) wait 2 seconds after plugging in the sensor and hold the `boot` key for about a second (next to the USB plug).
4) a new device joins and is displayed:
	![](https://github.com/energyleaf/energyleaf/wiki/images/z2m_found.png)
5) rename the device to `energyleaf_digital`:
	![](https://github.com/energyleaf/energyleaf/wiki/images/z2m_found_rename.png|250)
6) the sensor is successfully paired when next to the image small blue arrow appears and the Model is identified as `A-Energyleaf-Digital`:
	![](https://github.com/energyleaf/energyleaf/wiki/images/z2m_binding_finished.png)
7) click on the device, navigate to 'Settings' and set 'Debounce' to 4:
	![](https://github.com/energyleaf/energyleaf/wiki/images/z2m_debounce.png|350)

**Tips:**

The sensor stays in the interview phase (indicated by a blue dotted circle): 
- Joining and configuring takes a couple of minutes.
- Try pressing the 'Interview' button multiple times.
- Try pressing the `boot` button again to keep the sensor alive/awake and attentive.
- Keep the sensor close to the coordinator during the binding phase.

Completely remove the device from the pi/coordinator:
- Don't simply delete the device in the web UI. Delete it, then connect to the pi via SSH, stop the process of the Zigbee2mqtt, delete `/opt/zigbee2mqtt/data/coordinator_backup.json` and then retry to bind the sensor. This should not be necessary unless you are actively developing.

The device does not appear after multiple tries to bind:
- If device does not pop up at all, connect to the computer again, erase the flash of the sensor and reflash firmware to the devboard, See [flashing the firmware](Building_the_sensor#Flashing the firmware).