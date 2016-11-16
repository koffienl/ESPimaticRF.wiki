There is a very simple API over HTTP available to communicate with ESPimaticRF.
Basicly you need to contact the URL http://esp-ip/api with up to 2 variables: action and value.

# Reboot
action = [reboot]  
value = [true]  
Usage: Restart the ESP without confirmation  
Example: http://esp_ip/api?action=reboot&value=true  

# Last received
action = [GET]  
value = [lastreceived]  
Usage: Show the last received protocol on a node  
Example: http://esp_ip/api?action=GET&value=lastreceived  