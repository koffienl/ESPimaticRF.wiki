You can add RF 433 Mhz sender and/or receiver to any ESP8266 (homeduino or node). Make sure you are using the correct RF  [hardware](https://forum.pimatic.org/topic/487/hardware-tip-433-mhz-receiver-for-pimatic).  

# Sender
Connect the VCC (if possible) to a 5v pin on your ESP8266. If you only have 3.3v pin use that one. Some ESP8266 devboards might output 5v to a VIN pin, check your documentation!
Connect the GND to a GND pin on the ESP8266
Connect to DATA pin to a free pin on your ESP8266. Check your documentation for the ESP if you can freely use the pin and what the GPIO naming is for that pin. Recommended is to use GPIO 4

# Rceiver
Connect the VCC (if possible) to a 5v pin on your ESP8266. If you only have 3.3v pin use that one. Some ESP8266 devboards might output 5v to a VIN pin, check your documentation!
Connect the GND to a GND pin on the ESP8266
Connect to DATA pin to a free pin on your ESP8266. Check your documentation for the ESP if you can freely use the pin and what the GPIO naming is for that pin. Recommended is to use GPIO 5