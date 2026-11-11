# Hardware

This wiki page covers physically building the sensor and flashing the firmware.
Most modern German digital electricity meters (mMe) with an SML-capable IR interface should work.
The sensor uses an IR reader to read the following OBIS codes from an SML-compatible reader:

| Value      | Primary | Description        |
| ---------- | ------- | ------------------ |
| Energy In  | 1.8.0   | Total in kWh       |
| Energy Out | 2.8.0   | Total in kWh       |
| Power      | 16.7.0  | current power in W |

#### Building the Sensor
See the sensor table of the [Bill of Materials (BOM)](https://github.com/energyleaf/energyleaf/wiki/BOM) and tools for all parts needed to build the sensor.
Print the sensor housing parts from the [`3d_models`](https://github.com/energyleaf/energyleaf/tree/main/3d_models) folder.

We found that the best way to build the sensor is placing the ring magnet into the 3d printed base and fix the base to a metal piece as a sturdy base. You can add some Kapton or electrical tape onto the magnet if you are worried about shorts. Then go on to the following steps:
1) Place the IR reader PCB in the base to fix it.
2) Pull some small beads of solder lead on the four pads at the bottom of the IR reader PCB and solder 4 short (about 5cm) lengths of wire on the pads so that they point inwards.
3) Pull the wires through the 3d printed middle part and snap it onto the bottom.
4) solder the wires to the devboard board according to the wiring diagram and snap the devboard on the middle part.

**Wiring diagram:**

| IR reader PCB | devboard |
| ------------- | -------- |
| VCC           | 3.3V-OUT |
| GND           | GND      |
| RX            | D10      |
| TX            | D9       |
|- |- |

You can compare the pins to the online manual [seeedstudio ESP32-C6](https://wiki.seeedstudio.com/xiao_esp32c6_getting_started/#front).

Prepare the 3d printed housing by screwing the pigtail into the housing and screw the antenna into the pigtail.
Connect the pigtail to the U.FL connector of the devboard. We recommend [binding the sensor to the coordinator](Binding_the_Sensor) with the housing still removed, so that the buttons on the devboard are easily accessible.

#### Building the firmware
> If you do not wish to build the firmware yourself, you can use the supplied prebuild binary from the Github release page.

If you wish to manually build the firmware, you need to install [ESP-IDF v5.5.4](https://docs.espressif.com/projects/esp-idf/en/v5.5.4/esp32c6/get-started/index.html). It is recommended to use the VS Code extension.

Open the [`firmware`](https://github.com/energyleaf/energyleaf/firmware/) folder in VS Code and the project should be discovered by the ESP-IDF automatically. Make sure the target is set to `ESP32-C6`.
You can use the wrench status bar icon to build the firmware and the flash icon to flash the firmware, if it prompts you to find the connected ESP, choose `UART`.

#### Flashing the firmware
If you only want to flash the provided firmware, you can install [esptool](https://docs.espressif.com/projects/esptool/en/latest/esp32/installation.html#how-to-install). It is recommended to install it into a .venv environment.

Simply connect the sensor with a USB-C cable to the dev machine and put the devboard in bootloader mode by holding the `boot` key (right of the USB port) and pressing the `reset` key (left of the USB port) once, releasing the `boot` key afterward.

You can now erase the flash of the devboard with:
```bash
esptool erase-flash
```
Be warned, that this will delete the NVRAM of the chip. If the sensor was bound to a base station/coordinator before, you will need to go through the binding procedure again.

To flash the supplied firmware, [download the binary](https://github.com/energyleaf/energyleaf/releases/download/0.3.1/energyleaf_esp-digital_firmware.bin) and use `esptool` like this:
```bash
esptool --chip esp32c6 write-flash  0x0 energyleaf_esp-digital_firmware.bin --flash-mode dio --flash-size 2MB --flash-freq 80m
```
