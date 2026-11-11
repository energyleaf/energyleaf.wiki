# Getting Started Guide

>Please see  [Limitations](https://github.com/energyleaf/energyleaf/wiki/Limitations) about the requirements in your Household and the limitations of the Zigbee transmit distance.
>Also the [Bill of Materials (BOM)](https://github.com/energyleaf/energyleaf/wiki/BOM) for the required hardware.

If you would like to run the Energyleaf stack in your own household quickly, you can choose Path A, using the premade Raspberry Pi image, which skips configuration of the application and the base station.
If you want to deploy the application and prepare a fleet of sensors and base stations, choose Path B.
#### Path A:
You would like to host the complete Energyleaf app in your household on your local network using the supplied premade Raspberry Pi image. 
The image starts a fully configured application, database, and all parts of the base station on a single Raspberry Pi. 
You need to build the sensor and bind it to the coordinator. To flash the sensor firmware and Raspberry Pi, you will need a USB-C cable, a computer on which you can install software, and an SD Card reader.
>After following the steps, the application is ready to be used. You do not need to create a user or a sensor in the application. The default sensor is already attached to the default admin user and the authentication token is written to the base station software.

1) Building and flashing the sensor:
	You will need to prepare the sensor placed on your electricity meter. Head over to [Building the Sensor](https://github.com/energyleaf/energyleaf/wiki/Building_the_sensor) for instructions to build and flash the sensor.
2) Preparing the Rasberry Pi:
	We will flash an SD Card with the supplied image. You can download it from the [Github Releases page](https://github.com/energyleaf/energyleaf/releases/download/0.3.1/energyleaf_rpi_image_configured_total.img.gz).
	Install the [Raspberry Pi Imager](https://www.raspberrypi.com/software/) and plug your SD card into your computer.
	Open the Raspberry Pi Imager, choose 'Raspberry Pi 4':
	![imager selection](https://github.com/energyleaf/energyleaf/wiki/images/imager_selection.png|350)
	Then select your connected SD Card and under OS, scroll down and click 'Custom':
	![imager custom](https://github.com/energyleaf/energyleaf/wiki/images/imager_custom.png|350)
	Select the image file you downloaded from the Github Release page.
	Let the Imager write and verify the SD Card.
	After it is finished, install the SD Card into the Raspberry Pi.
3) Binding the Sensor to the Raspberry Pi:
	With the sensor build and the Raspberry Pi prepared, you can boot up the Raspberry Pi with a USB power supply. Also connect it to your Internet router using a LAN cable. 
	You can now continue with binding the sensor to the base station. Follow the instructions at [Binding_the_Sensor](Binding the Sensor).
4) Installing the sensor in the household:
	When the configuration of the sensor has finished, the sensor can be placed on your electricity meter. Follow the instructions at [Installing the Sensor](https://github.com/energyleaf/energyleaf/wiki/Installing_the_Sensor) for guidance.
5) Start using the app:
	Visit http://energyleaf-base:3000, or grab the IP address of the Rasberry Pi from your router. The app is now fully ready to be used using the preconfigured login of `admin@local.mail` and password:`local.admin`.


**Tips:**
- The Raspberry Pi image has a `energyleaf` user with password: `energyleaf` for SSH access, on first connect you are prompted to change the password.

- The image comes with an admin user in Energyleaf with the credentials email: `admin@local.mail`and the password: `local.admin`. It is recommended to change the password.

- The first boot of Golden Image takes a while, as it is resizing the filesystem to your SD Card.

- If it does not ever boot (or both LEDs at the back of the Raspberry Pi are always on), try booting it without networking attached until the green LED stops flashing rapidly, then connect to the network and restart.


#### Path B:
This guide outlines the steps required to configure the complete stack manually. It is intended for users who require greater control over application settings or wish to host the application for multiple users on a dedicated server.

**Requirements:**
The [Bill of Materials (BOM)](https://github.com/energyleaf/energyleaf/wiki/BOM) still applies, as all parts are still needed to build the base station. In addition, you will need a compatible container host to deploy your applications. 1vCPU and 2GB RAM are sufficient for the application. More resources are suggested if you are hosting the database on the same machine. The application was tested with [Docker](https://docs.docker.com/engine/install/) and rootless [Podman](https://podman.io/docs/installation).

1) Building and flashing the sensor:
	You will need to prepare the sensor placed on your electricity meter. Head over to [Building the Sensor](Building_the_sensor) for instructions to build and flash the sensor.
2) Deploy the application to the server:
	Follow the guide at [Deploying the Application](https://github.com/energyleaf/energyleaf/wiki/Deploying_the_Application) to configure and deploy the application and the sidecar.
3) Create a sensor in the application:
	See the page [Adding a new sensor the Instance](https://github.com/energyleaf/energyleaf/wiki/Deploying_the_Application#adding-a-new-sensor-to-the-instance) to configure a sensor in the application and generate an authentication token.
4) Set up the Raspberry Pi and bind the sensor:
	You will need to set up the Raspberry Pi as a base station. The wiki page [Preparing the Raspberry Pi](https://github.com/energyleaf/energyleaf/wiki/Preparing_the_Raspberry_Pi) walks you through the steps. If you are planning to roll out the application and sensor to multiple users, you can create a disk image file after the last step of the guide before you restart the Raspberry Pi. This will make it easy, as you will only have to flash the image, boot the Raspberry Pi and exchange the `AUTH_TOKEN`.
Afterward, continue to [Binding the Sensor](https://github.com/energyleaf/energyleaf/wiki/Binding_the_Sensor) to pair the sensor with the base station.
5) Continue by creating the required users and attaching the sensors to the users:
	[Deploying the Application](https://github.com/energyleaf/energyleaf/wiki/Deploying_the_Application#adding-a-new-user-to-the-instance) shows how to create a user with your required permissions. The page also details how to attach the sensor to the user.