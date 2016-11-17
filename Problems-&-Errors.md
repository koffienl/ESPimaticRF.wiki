# I'm getting errors when I try to compile the sketch
- Are you using the recommended Arduino ID version (Arduino IDE 1.6.5)
- Are you using the recommende ESP8266 core for Arduino (ESP8266 2.3.0)
- Are you sure all the provided libraries are on the correct location and used (make sure to check if you have multiple versions of the same library and wich version is used by the compiler)

# I'm getting a error on starting the pimatic-homeduino plugin
- The pimatic-homeduino plugin has mandatory settings for the receiverPin and transmitterPin. Unfortunately, the plugin has hardcoded limitations (receiverPin must be either 0 or 1, transmitterPin must be between 2 and 13). Becayse of these limitations ESPimaticRF can't used the pin numbers provided by the pimatic-homeduino plugin. Just use some default pin numbers in the pimatic-homeduino configuration and enter the correct pin numbers in the ESPimaticRF [config page](https://github.com/koffienl/ESPimaticRF/wiki/Installing-ESPimaticRF#configuring-the-homeduino) 