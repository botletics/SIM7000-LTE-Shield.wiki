By default the baud rate of the SIM7000 is 115200 but this is too fast for software serial to run reliably and data may be lost, causing some commands not to run or display properly. As a first-time setup, open and upload the ["FONA_LTE_setbaud.ino"](https://github.com/botletics/NB-IoT-Shield/tree/master/Code/examples/FONA_LTE_setbaud) sketch:

[[https://github.com/botletics/NB-IoT-Shield/blob/master/Media/Arduino%20IDE%20Example%20Screenshot.png]]

At first the Arduino will attempt to communicate with the SIM7000 at 115200 baud rate and if successful, will send an AT command to change the baud rate to 4800:

[[https://github.com/botletics/NB-IoT-Shield/blob/master/Media/Set%20Baud%20Serial%20Monitor%201.PNG]]

Next, the Arduino will attempt to communicate with the new baud rate and if successful you should see the module details printed out again at the bottom, this time with no weird characters!

[[https://github.com/botletics/NB-IoT-Shield/blob/master/Media/Set%20Baud%20Serial%20Monitor%202.PNG]]

NOTE: For my particular unit I found that it didn't remember the 4800 setting. I will have to test with other units to verify, but it doesn't seem to retain it and goes back to 115200!