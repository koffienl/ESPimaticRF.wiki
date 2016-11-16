# Installing ESPimaticRF
When installing for the first time, download all the files from the repo to your local PC. Compile the sketch in **Arduino IDE 1.6.5** with ESP8266 boardmanager **2.3.0** (got compilation errors? Check these versions first).
Make sure you select the correct board, so there is enough space for the files on SPIFFS.
Upload the compiled sketch to your ESP.
After booting up the ESP it will be in SoftAP mode. SSID is ESPimaticRF, password is espimaticrf. Go to http://192.168.4.1 and enter your own wifi credentials, after entering the ESP will reboot with the new wifi settings. Find the IP in your local network (or view on the serial monitor). Go to http://esp-ip and upload all the supplied HTML/JS files in the folder 'SPIFFS' to SPIFFS with the presented upload page. If you want you can gzip all the files before uploading.

For the last time, reboot your ESP and go to the http://esp-ip address, it will show you a full GUI where you can configure everything. First: go to Menu -> System -> Config.

# Configuring the homeduino
- Mode: set to homeduino
- Receiver pin: enter the **GPIO** number (sometimes called 'arduino pin') used for a local RF 433 Mhz receiver. Leave empty when you are not connecting a receiver to the ESP
- Transmitter pin: enter the **GPIO** number (sometimes called 'arduino pin') used for a local RF 433 Mhz sender. Leave empty when you are not connecting a receiver to the ESP
- Receive action: when a local RF 433 Mhz receiver is attached select 'Send to Pimatic' otherwise set to 'Do nothing'
- Transmit action: when a local RF 433 Mhz receiver is attached select 'Transmit with local RF' or 'Both' otherwise set to 'Transmit to alle nodes' or 'Do nothing'
- Wifi SSID: already configured after initial config, here you change the wifi SSID
- Wifi Password: already configured after initial config, here you change the wifi password

Click on the save button to write you changes to the config and reboot the ESP

# Configuring the node
- Mode: set to node
- Receiver pin: enter the **GPIO** number (sometimes called 'arduino pin') used for a local RF 433 Mhz receiver
- Transmitter pin: enter the **GPIO** number (sometimes called 'arduino pin') used for a local RF 433 Mhz sender
- Receive action: you can choose 'Do nothing' or 'Send to Pimatic'
- Transmit action: you can choose 'Do nothing' or 'Transmit with local RF'
- Pimatic address: Enter the IP address or hostname for the server running Pimatic
- Pimatic port: Enter the port of the Pimatic webserver (usually: 80)
- API key: Enter the API key used in the [pimatic-homduino plugin](https://pimatic.org/plugins/pimatic-homeduino/)
- Black/Whitelist mode: you can choose 'Allow everything' , 'Allow everything except blacklist' or 'allow nothing except whitelist'
- Wifi SSID: already configured after initial config, here you change the wifi SSID
- Wifi Password: already configured after initial config, here you change the wifi password

Click on the save button to write you changes to the config and reboot the ESP