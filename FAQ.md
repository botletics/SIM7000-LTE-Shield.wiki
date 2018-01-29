Here is a list of commonly-asked questions and issues:

## General Questions
**_Q: What boards is this shield compatible with?_**

A: This shield is directly compatible with 5V Arduino boards that have the standard Arduino header configuration and software serial RX support on pin 10. This includes Arduino Uno, Mega, and Leonardo. However, feel free to manually wire up the board instead of using it as a "shield" (in the sense of the term) to make use of the additional hardware serial ports on many Arduino boards including Arduino Mega, Due, Zero, and many more. This will allow you to use a higher baud rate (115200) without changing the default baud of the SIM7000 module. Please refer to the [inout documentation](https://github.com/botletics/SIM7000-LTE-Shield/wiki/Pinouts)

**_Q: Does this shield work with Raspberry Pi?_**

A: Certainly! You just have to wire it up externally and I've included [full documentation of the shield's pinouts](https://github.com/botletics/SIM7000-LTE-Shield/wiki/Pinouts). Note that since the Raspberry Pi runs on 3.3V logic you will need to follow the instructions on how to supply your own logic voltage by using the solder jumper on the back of the board. Note: This feature is only implemented for boards during or after 1 Feb 2018.

**_Q: I live in XXXXXXXXXX. Which version should I choose?_**

A: There are three versions of the shield and it's important that you select the right one! For help on how to check which LTE bands are used in your country and how to select the appropriate shield version, please visit this [Github wiki page](https://github.com/botletics/SIM7000-LTE-Shield/wiki/Board-Versions).

**_Q: Does the SIM7000 shield have audio support?_**

A: Unfortunately, no, this shield doesn't currently have audio support. However, I'm planning on making a new high-speed LTE shield right after this one that does have audio so stay tuned! Also, voice over LTE (VoLTE) seems to be under development by SIMCom engineers.

## Problem Debugging

**_Q: My shield isn't turning on when I power my Arduino. What's going on?_**

A: This is perfectly normal! The shield only turns on when the PWRKEY pin (pin D6 on the Arduino) is pulsed LOW. This is taken care of in the example sketches I provide, so after you upload and run the code the shield should turn on shortly thereafter! If the green power LED on the shield doesn't turn on shortly after running the example sketch, see the next section. The shield must be on in order for the Arduino to find and communicate with it!

**_Q: The shield still isn't turning on, even after running the example sketch._**

A: It might be that the physical connection between the stacking female headers and the Arduino headers isn't very secure. To debug the problem, try using a male-to-male jumper wire to temporarily connect pin D6 to GND for about half a second or so and see if the shield turns on. If it does, the physical connection of the headers might be an issue. To remedy this, tin the stacking female header contacts (mainly 5V/GND, D6, D10, and D11 pins) with a small amount of solder to make the connection more secure and see if that helps.

**_Q: The shield always measures about 3600mV regardless of my battery level. Why is that?_**

A: The SIM7000 module operates on a regulated 3.6V and therefore the supply voltage it measures will always be around 3600mV. If you need to measure the battery level itself, I would suggest using the Arduino to measure that.

**_Q: My shield isn't connecting to the network with a SIM card is inserted. How do I fix this?_**

A: The first thing you should do is make sure your SIM card is activated online. For a Hologram SIM card activate it on the [Hologram dashboard](https://dashboard.hologram.io/). When activating you should also make sure you have the [appropriate zone selected](https://hologram.io/finding-best-iot-cellular-coverage/) (zone 1 or 2). Next, in the Arduino code go to the line that says "fona.setGPRSNetworkSettings(F("hologram"));" and make sure you have the right APN settings entered. By default it's set to work with a Hologram SIM card. Also check to make sure the antenna is properly connected (remember, the antenna wires criss-cross). After that's done, run the "FONA_LTE_Test" sketch and enter the command "n" to see the network registration. If it says "Searching" wait a little bit and see if it connects. If it doesn't, enter the command "G" to enable GPRS and set the APN then see if it connects to the network. Some networks are simply not supported and I cannot guarantee that this shield will work with all SIM cards. I can confirm that the Hologram SIM card works on the Verizon network in the USA, and the AT&T Trio SIM card also works in the USA. Anything other than Verizon or AT&T is not guaranteed to work but please let me know if you did get another carrier working!

**_Q: When I use a different SIM card my SIM7000E seems to be restarting constantly. What's causing this?_**

A: Some users in Europe have indicated that certain SIM cards cause the SIM7000 to reboot over and over again. The issue seems to be an issue with network registration and a user said "AT+COPS=0" stopped the rebooting. The rebooting also doesn't seem to occur with Hologram SIM cards. The exact cause is still being investigated. All shields during or after the Indiegogo campaign on 1 Feb 2018 ship with a free Hologram SIM card.