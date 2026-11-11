# Installing the Sensor
This wiki page details how to install the sensor onto the electricity meter.
>It is recommended for the sensor to have finished the binding process and to be completely assembled (the housing clipped onto the base)

1) The Raspberry Pi is plugged into the internet router using a LAN cable and is reachable from the network (if Energyleaf is deployed on an external server, make sure the Raspberry Pi can reach it).
2) Unlock the electricity meter using the PIN requested from the grid operator. Some grid operators offer a manual for their type of electricity meter.
   The extended dataset transmission (erweiterter Datensatz) must be enabled by cycling through the Settings until we can set `inF = on`. We recommend setting `Pin = off` during the first unlock so that you do not have to reenter the unlock pin. Be advised that this allows anyone with access to the electricity meter to view all detailed information.
3) Power the sensor with a power adapter or with a (large) power bank. If you are using a power bank, use a USB-C to USB-C cable as outlined in [Limitations](https://github.com/energyleaf/energyleaf/wiki/Limitations).
4) The sensor is placed on top of the electricity meter:
	Look for the two eye-like diodes in the corner of the electricity meter. Align the two diodes on the bottom of the sensor with the electricity meter. Often the IR diodes have different colors, with the white LED usually sending the darker one receiving. Make sure to align the receiving diode of the sensor with the sending diode of the electricity meter.

**Tips:**
- On some electricity meters the meter's internal sending diode disturbs the receiving diode of the meter. In those cases we found that placing a small piece of electricity tape over the sending diode of the electricity meter before placing the sensor eliminates the issue.

- If you cannot make out any difference in the diodes of the electricity meter, you can simply place the sensor and wait a couple of minutes if you receive a reading in the application. If not, simply rotate the sensor until you do.

- See [Limitations](https://github.com/energyleaf/energyleaf/wiki/Limitations) on how to power the sensor with a power bank and if you experience connection issues like outages.