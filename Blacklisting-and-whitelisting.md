One of the unique features of ESPimaticRF is the option to blacklist or whitelist a specific device on a specific node  
Let's take the following situation: You have a ESPimaticRF homeduino connected to your Raspberry Pi (without local RF 433 Mhz hardware) and one ESPimaticRF node in the living room. Everything works fine, but every now and then you miss some RF traffice coming from a device in a bedroom (and also you have some misses on that device receiving RF commands coming from the node).  
The solution is simple: just configure a second node and place it in the bedroom, problem solved?  
This works without a problem, but now you have doubled your RF traffic causing RF collisions and more importantly that specific RF dimmer in the living room is receiving 2 times the ON signal (one from each node) causing it to go into dimming state!  
That's when you want to use blacklisting / whitelisting. The solution is very simple: configure your seconde ESPimaticRF as a node and send the RF signal for the device in the bedroom. Now go to the black/whitelist page (Menu -> System -> Black/Whitelist). You should see the protocol information of the RF device you just send.  
Press the 'whitelist' button. The device is now whitelisted. Go to the config (Menu -> System -> Config) and change the 'Black/Whitelist mode' to 'Allow nothing except whitelist'.  Place this node in the bedroom.  
Now do the same for the node in the living room, but this time you set the received device as blacklisted and you put the 'Black/Whitelist mode' to 'Allow everything except blacklist'.  

When homeduino has some RF signals to send, both nodes receive the same command. The node in the living room will relay every RF signal except the blacklisted device.  
The node in the living room will relay nothing except the whitelisted device.  

Please note: blacklisting and whitelisting is only used for the 'broadcasting' of RF signals. Receiving of RF on the nodes (and transmitting to Pimatic) is not limited to any blacklist or whitelist.
Als note: this only works for protocols recognised by the homeduino. At this moment (v0.0.3) not every Pimatic protocol is integrated in ESPimaticRF. When a protocol can not be recognized, it will be named as protocol 'unknown'. These protocols can't be listed.  

A received device will only be displayed on the black/whitelist page when it is not already listed.  
When you want to remove a device from the listing, simply go to Black/Whitelist page and click on the device, a popup will appear asking if you want to remove the listed device.