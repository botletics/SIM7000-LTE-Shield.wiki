## Set Baud Rate Example
Now that you've set up the Arduino IDE it's time to set up the SIM7000 module itself! Whenever you communicate with the SIM7000 you will need it to be powered with a LiPo battery (with a capacity of at least 500mAH) so go ahead and plug one into the JST connector! In this section we will be setting the serial baud rate to a lower rate. However, if you want to skip this you can go on to the next section because so far from my experimenting the module runs just fine on the default 115200 baud rate with the exception of strange letters appearing occasionally (for example, "A" could turn into "@" in the serial monitor). However, this anomaly doesn't seem to affect the code itself!

In Arduino IDE navigate to File -> Examples -> Adafruit FONA Library -> FONA_LTE_setbaud and load the example sketch. Remember, the library itself is still called "Adafruit FONA Library", not "LTE_Shield" or whatever you named the folder containing the library.

[[https://github.com/botletics/NB-IoT-Shield/blob/master/Media/Arduino%20IDE%20Example%20Screenshot.png]]

Select the appropriate board under Tools -> Board. In most cases it will be the Arduino UNO:

[[https://github.com/botletics/NB-IoT-Shield/blob/master/Media/Arduino%20IDE%20Boards%20Screenshot.png]]

If you are using the Shield with as a standalone module (not as a shield) or with a board other than Arduino UNO, please check the pin definitions at the top of the code. Once you have confirmed everything, press upload to load the sketch to your board! Open the serial monitor (Tools -> Serial Monitor) to see the code do its trick! At the start of the code it should turn on the SIM7000 module and you should see the green "PWR" LED turn on. If it doesn't you'll never be able to communicate with it! At the end if it was successful you should see "FONA is OK" and it should print out the module's IMEI number at the bottom.