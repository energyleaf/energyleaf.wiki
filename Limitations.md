# Limitations
Some parts of the application are currently not working as intended. Additionally there are some aspects of the software that you need to be aware of, especially if manually deploying the stack.
In addition, this shows the addresses the limitations of the Zigbee transmission in buildings.

**Limitations of the sensor:**
- The power draw from the sensor was measured as less than 10000 mAh/month during our field experiment, measured during recharging the power bank after the field experiment. We used large 50 Ah power banks. It should be preferred to power the sensor with a power adapter for long-term installation. You will not get any notification about a low battery or a sensor that is not transmitting.

- The Zigbee smart home wireless protocol does not penetrate floors well, especially difficult going from the basement into the first floor, presumably due to thicker concrete, steel beams, and metal pipes. Modern buildings (younger than the 1970s) are seemingly less affected. If you run into issues, you can extend the mesh network with a Zigbee router device. A Zigbee message is passed along devices in the mesh network using an optimal path that the network finds on their own. In our experiment we used simple and cheap IKEA smart plugs as router devices (nearly all mains-powered devices are router devices). To add them, simply put the coordinator on the Raspberry Pi into binding mode again, bind the router device as per the device instructions, and then make Zigbee2mqtt generate a network map under the 'Network' tab. We found this helps with building an optimal network route for the sensor end device. It is recommended to place a router device on each floor of the building.

- If the internet router is at a suboptimal place and connecting via a LAN cable puts the Raspberry Pi in a bad place to receive the Zigbee signal, you can connect the Raspberry Pi via Wi-Fi. We found that the Wi-Fi signal does not noticeably disturb the Zigbee signal, as the traffic on the Wi-Fi is minimal.

**Limitations of the application:**
- The MAD-based algorithm used to determine peaks and anomalies does not have a lower limit on what is declared as a peak. This might result in marked peaks and anomalies with an average power of only multiple watts.

- If a sensor is paired with a user, the admin is asked about the current meter reading. The first real measurement will think since the last timestamp (creation of the sensor in the app) and the current measurement, the difference between the two readings was consumed. If the first input meter reading while pairing the sensor is too low, the difference might become too large so that the app rejects the reading (and also future readings). Either when pairing the sensor, you set a value within a couple of kWh of the reading during the installation of the sensor, or you delete the first entry in the `energy_data` table with the created `Sensor_ID`. If you are preparing multiple sensors ahead of time, the simplest way is deleting the first row in the database. For at-home installations, simply insert an up-to-date reading. Make sure to not insert an assumed reading higher than the current reading at the time of the sensor installation, as readings lower than the last are also rejected.

- Currently sending the email on anomalies and report generation is not working as intended.

- From the admin panel it is possible to assign a sensor to a user to which a sensor is already assigned. This is not an intended use of the application.

- Authentication and session cookies are currently also sent over plain http://. We strongly recommend transport security in a production setup outside the local network.
