Here is a list of commonly-asked questions and issues:

**_Q: My shield isn't turning on when I power my Arduino. What's going on?_**

A: This is perfectly normal! The shield only turns on when the PWRKEY pin (pin D6 on the Arduino) is pulsed LOW. This is taken care of in the example sketches I provide, so after you upload and run the code the shield should turn on shortly thereafter! If the green power LED on the shield doesn't turn on shortly after running the example sketch, see the next section. The shield must be on in order for the Arduino to find and communicate with it!

**_Q: The shield still isn't turning on, even after running the example sketch._**

A: It might be that the physical connection between the stacking female headers and the Arduino headers isn't very secure. To debug the problem, try using a male-to-male jumper wire to temporarily connect pin D6 to GND for about half a second or so and see if the shield turns on. If it does, the physical connection of the headers might be an issue. To remedy this, tin the stacking female header contacts (mainly 5V/GND, D6, D10, and D11 pins) with a small amount of solder to make the connection more secure and see if that helps.

**_Q: The shield always measures about 3600mV regardless of my battery level. Why is that?_**

A: The SIM7000 module operates on a regulated 3.6V and therefore the supply voltage it measures will always be around 3600mV. If you need to measure the battery level itself, I would suggest using the Arduino to measure that.

**_Q: My shield isn't connecting to the network with a SIM card is inserted. How do I fix this?_**

A: The first thing you should do is make sure your SIM card is activated online. You should also go to the line that says "fona.setGPRSNetworkSettings(F("hologram"));" and make sure you have the right APN settings entered. Also check to make sure the antenna is properly connected (remember, the antenna wires criss-cross). After that's done, run the "FONA_LTE_Test" sketch and enter the command "n" to see the network registration. If it says "Searching" wait a little bit and see if it connects. If it doesn't, enter the command "G" to enable GPRS and set the APN then see if it connects to the network. Some SIM cards are simply not supported and I cannot guarantee that this shield will work with all SIM cards. I can confirm that the Hologram SIM card works on the Verizon network in the USA, and the AT&T Trio SIM card also works in the USA. Anything other than Verizon or AT&T is not guaranteed to work but please let me know if you did get another carrier working!