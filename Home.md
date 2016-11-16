Welcome to the ESPimaticRF wiki!

# Current version : 0.0.3

# What is ESPimaticRF?
With ESPimaticRF you can send and receive 433 Mhz signal from and to [Pimatic](http:/pimatic.org). Normally you would install a Arduino Nano on the Raspberry Pi, loaded with the homeduino software for RF sending and receiving RF 433 Mhz signals.

The problem with such a setup is that sometimes the RF coverage between Raspberry Pi and the RF device is insufficient, resulting in not always turning the device on or off. With ESPimaticRF you can relay such signals over wifi. You install one ESP8266 in 'homeduino' mode and connect it to the Raspberry Pi (or whatever hardware platform you use for Pimatic), and you install one or more ESP82696 in 'node' mode somewhere in the area (as long as it is in wifi range).

Now, when you toggle a RF device in Pimatic the signal is picked up by the homeduino ESP and send over wifi to all the nodes. The nodes will relay the signal using local attached RF 433 Mhz hardware.

Receiving of RF signals works the same: One or more nodes receive the RF 433 Mhz signal and relay this to pimatic over wifi.

It is possible to attach RF 433 Mhz sender and receiver to the homeduino ESP and also use these for sending and receiving.

# Hardware requirements:
- ESP8266 (highly recommended: 4M flash. Tested with Wemos D1 mini & NodeMCU)
- RF 433 Mhz transmitter (highly recommended superheterodyne type)
- RF 433 Mhz receiver (highly recommended superheterodyne type)

# Software requirements:
- Arduino IDE 1.6.5 (others not tested)
- ESP8266 by ESP8266 Community version 2.3.0 for Arduino (others not tested)

# Features:
- One 'master' (homeduino), multiple 'slaves' (node)
- Black- and whitelisting of devices on the node
- Sit and forget: just install the network of homeduino/nodes and user Pimatic as you are used to
- OTA firmware update