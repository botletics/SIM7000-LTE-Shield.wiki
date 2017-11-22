Go back to File -> Examples -> Adafruit FONA Library but choose the "FONA_LTE_Test" example sketch. Again, make sure the pin definitions are correct. Upload this sketch and open the serial monitor! It should communicate with the LTE module, print out the IMEI number and print a big list of options for you to test. By default the serial monitor baud rate should be set to 115200 and you will need to choose "Both NL and CR" (newline and carriage return) in order to send the commands properly. At the top of the serial monitor simply enter the letter of the function you want to test and press enter (or click "Send" at the top right of the serial monitor).

[[https://github.com/botletics/NB-IoT-Shield/blob/master/Media/Serial%20Monitor%20Settings.PNG]]

## Trying out Commands!
- Try a command like "b" (without quotes) and you should get the battery voltage and percentage!

[[https://github.com/botletics/NB-IoT-Shield/blob/master/Media/FONAtest%20Batt%20Example.PNG]]

- Type "n" and press enter to check the network registration. You should see "Registered (home)". If not, check if your antenna is attached as well as your LiPo battery!
- Check the network signal strength by entering "i". You should get an RSSI value; the higher this value the better! Mine was 31, which indicates the best signal strength bracket!
- Now enter "G" to enable GPRS. This sets the APN and is crucial for getting your device connected to the web! If you see "ERROR" try turning GPRS off by using "g" then try again.
- To test if you can actually do something with your module, enter "w". It will prompt you to enter the URL of the webpage you want to read, and copy/paste the example URL "www.adafruit.com/testwifi/index.html" and press enter. Shortly thereafter it should give you a test message like "if you see this then it works!"
- Now it's time to test the GPS! Enable power to the GPS using "O"
- Enter "L" to query the location data. Note that you might have to wait around 7-10s before it will get a fix on the location. You can keep entering "L" until it shows you some data!
- Once it gives you data, copy and paste it into Microsoft Word or a text editor so that it's easier to read. You will see that the third number (the numbers are separated by commas) is the date and time, and the next three numbers are the latitude, longitude, and elevation (in meters) of your location! To check if it was accurate, go to [this online tool](http://www.mapcoordinates.net/en) and search your current location. It should give you the lat/long and altitude and compare these values with the one your GPS gave!
- Have fun with the other commands and check out the example "IoT_Example" sketch for a cool example on how to send data to a free cloud API via LTE!

Pretty cool huh? Now enter "O" (upper case) to turn on GPS. It will take a little time to establish connection with the GPS satellites, so be patient and enter "L" periodically. If successful you should see a bunch of numbers separated by commas. This particular data format is called "NMEA" and is used for GPS data. The output will also include a description of what value is what and copying/pasting the string into a text editor might be easier to read! You should see the time, date, latitude, longitude, elevation in meters, and much more! You can check to see if the latitude and longitude position is accurate by searching your location in Google maps, right-clicking on the location, then clicking "What's here?" to see the lat/long values on the bottom.

To test out the web functionality, first enable GPRS by entering "G" then enter "w" (lower case) to read a webpage and enter "www.adafruit.com/testwifi/index.html" (the example). If you see the message, it works!

Now have fun with other commands!

NOTE: Currently many features are still being tested or under development. Stay tuned for the latest updates!