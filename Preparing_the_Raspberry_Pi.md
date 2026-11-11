# Preparing the Raspberry Pi
> This is not needed if you are using the premade image.

This wiki page describes how to prepare a Rasberry Pi as the base station.
You will need the [Raspberry Pi Imager](https://www.raspberrypi.com/software/) to download and flash the latest operating system.
> You will have to be familiar with using the console.

1) Install **RaspberryPi OS Lite** (in Raspberry Pi Imager: OS -> Raspberry Pi OS (other) -> Raspberry Pi OS Lite (64-bit)) using latest rpi imager. you may add a user and your wifi credentials, but make sure to enable ssh login and remember the hostname, as we will use it to connect to the pi later on
>The flasher automatically ejects the media so you might need to reinsert it.
2) Append the cloud-init file `user-data` in the `rootfs` partition of the flashed SD Card
	merge the following into the `user-data` file:
	```yaml
	users: 
	  - default 
	  - name: energyleaf 
	    shell: /bin/bash 
	    groups: [users, adm, dialout, audio, netdev, video, plugdev, cdrom, games, input, gpio, spi, i2c, render, sudo] 
	    sudo: ALL=(ALL) NOPASSWD:ALL 
	    lock_passwd: false 
	    plain_text_passwd: energyleaf   
	rpi: 
	  interfaces: 
	    i2c: true 
	    serial: 
	      console: false 
	      hardware: true 
	  enable_usb_gadget: true
	```
	also add this item to the existing `runcmd:` list:
	```yaml
	- |
	    printf 'dtparam=i2c_vc=on\ndtoverlay=miniuart-bt\ndtoverlay=i2c-rtc,pcf85063\n' >> /boot/firmware/config.txt
	```

3) Connect to the Raspberry Pi via SSH. From this point, all commands are run in a shell on the Raspberry Pi: `ssh energyleaf@<hostname>`
	>The hostname is the one you set in the flasher, if you did not change it, its `raspberrypi`.
	>The default password for the `energyleaf` user is `energyleaf` (set in the `user-data` file).

4) Configure the MQTT Broker
	First install the mosquitto broker:
	`sudo apt install -y mosquitto`
	Then edit the configuration file to require password authentication:
	```bash
	sudo tee /etc/mosquitto/conf.d/energyleaf.conf > /dev/null << 'EOF'
	listener 1883
	allow_anonymous false
	password_file /etc/mosquitto/pwfile
	EOF
	```
	 Set the password and correct the permissions:
	```shell
	sudo mosquitto_passwd -c /etc/mosquitto/pwfile energyleaf
	sudo chown -R mosquitto:mosquitto /etc/mosquitto
	```
	

5) Setup Zigbee2mqtt
	Follow the Guide at: https://www.Zigbee2mqtt.io/guide/installation/01_linux.html.
	Configure Zigbee2mqtt to run as system service and to start at boot. Do not start the service yet. 
	The installation guide installs the application into `/opt/zigbee2mqtt`, which we will assume as base directory for further configuration. 
	Create a configuration file in the directory `/opt/zigbee2mqtt/data` named `configuration.yaml`:
	```shell
	tee /opt/zigbee2mqtt/data/configuration.yaml > /dev/null << 'EOF'
	mqtt:
	  base_topic: zigbee2mqtt
	  server: mqtt://localhost:1883
	  user: energyleaf  
	  password: <password>
	serial:
	  port: /dev/serial0  
	  adapter: deconz
	frontend:
	  enabled: true
	homeassistant:
	  enabled: false
	advanced:
	  channel: 25
	  network_key: GENERATE
	  pan_id: GENERATE
	  ext_pan_id: GENERATE
	EOF
	```
	The password must be the same password MQTT authentication you set in step 4.
	To make the Zigbee2mqtt recognize the Energyleaf sensor, add a directory `/opt/zigbee2mqtt/data/external_converters` and add the file [`raspberrypi/external_converters/digital.js`](https://github.com/energyleaf/energyleaf/blob/main/raspberrypi/external_converters/digital.js) to the folder.
	```shell
	mkdir /opt/zigbee2mqtt/data/external_converters
	curl -L https://raw.githubusercontent.com/energyleaf/energyleaf/refs/heads/main/raspberrypi/external_converters/digital.js -o /opt/zigbee2mqtt/data/external_converters/digital.js
	```

6) Setup energyleaf-base-hc
	Create a folder `/opt/energyleaf` to host the energyleaf-base-hc binary and download the binary from the Github release into the folder:
	```shell
	sudo mkdir /opt/energyleaf
	sudo chown energyleaf:energyleaf /opt/energyleaf
	curl -L https://github.com/energyleaf/energyleaf/releases/download/0.3.1/energyleaf-base-hc-linux-arm64 -o /opt/energyleaf/energyleaf-base-hc-linux-arm64
	chmod +x /opt/energyleaf/energyleaf-base-hc-linux-arm64
	```
	Create the service file `/etc/systemd/system/energyleaf-base-hc.service` and enable the service as seen below. You will need to [create a sensor in the application](https://github.com/energyleaf/energyleaf/wiki/Deploying_the_Application#adding-a-new-sensor-to-the-instance) and copy the displayed sensor token to `AUTH_TOKEN`.
	 The `MQTT_PASSWORD` is the MQTT password you set in step 4. 
	 Take care to change `BACKEND_URL` to the domain/host of your Energyleaf web application instance. It must begin with `http(s)://` and might need the port if not running at 80/443. For example, if installed on your local network with the prebuild container image, it would be `http://<hostname>:3000`.
```shell
	sudo tee /etc/systemd/system/energyleaf-base-hc.service > /dev/null << 'EOF'
	[Unit]
	Description=EnergyLeaf Base hc Service
	After=network-online.target mosquitto.service
	Wants=mosquitto.service network-online.target
	
	[Service]
	Type=simple
	User=energyleaf
	Group=energyleaf
	WorkingDirectory=/opt/energyleaf
	ExecStart=/opt/energyleaf/energyleaf-base-hc-linux-arm64
	ExecStartPre=/usr/bin/sleep 30
	Restart=on-failure
	RestartSec=60
	Environment=BACKEND_URL=http://<hostname>:3000
	Environment=AUTH_TOKEN=<token>
	Environment=MQTT_HOST=mqtt://localhost:1883
	Environment=MQTT_USERNAME=energyleaf
	Environment=MQTT_PASSWORD=<password>
	
	[Install]
	WantedBy=multi-user.target
	EOF
```
```shell
	sudo systemctl enable energyleaf-base-hc.service
```
>If you are building multiple base stations, we recommend building a working image to this step and read the SD Card into an .iso file you can clone onto more SD Cards.

7) Reboot the Raspberry Pi and continue with [binding the sensor to the base station](https://github.com/energyleaf/energyleaf/wiki/Binding_the_Sensor).
	If you are only changing the authentication token, you can reload and restart the service like this:
	```bash
	sudo systemctl daemon-reload
	sudo systemctl restart energyleaf-base-hc.service
	``` 

**Tips:**
- To confirm the `energyleaf-base-hc.service` working, use:
	```bash
	sudo journalctl -lfu energyleaf-base-hc
	```
	The service will log every attempt to transmit a reading to the server.

- To read a more detailed log of Zigbee2mqtt if you encounter trouble with failing sensors or issues during binding, you can use:
	```bash
	sudo journalctl -lfu zigbee2mqtt.service
	```
	Make sure to use the service name set in step 5 if you manually configured the service.
	For the supplied Raspberry Pi image, where Zigbee2mqtt is running as a Docker container, use the following:
	```bash
	sudo docker logs -f energyleaf-base-z2m
	```