Go back to File -> Examples -> Adafruit FONA Library but choose the "FONA_LTE_Test" example sketch. Again, make sure the pin definitions are correct. Upload this sketch and open the serial monitor! It should communicate with the LTE module, print out the IMEI number and print a big list of options for you to test. By default the serial monitor baud rate should be set to 115200 and you will need to choose "Both NL and CR" (newline and carriage return) in order to send the commands properly. At the top of the serial monitor simply enter the letter of the function you want to test and press enter (or click "Send" at the top right of the serial monitor).

[[https://github.com/botletics/NB-IoT-Shield/blob/master/Media/Serial%20Monitor%20Settings.PNG]]

Try a command like "b" (without quotes) and you should get the battery voltage and percentage!

[[https://github.com/botletics/NB-IoT-Shield/blob/master/Media/FONAtest%20Batt%20Example.PNG]]

Pretty cool huh? Now enter "O" (upper case) to turn on GPS. It will take a little time to establish connection with the GPS satellites, so be patient and enter "L" periodically. If successful you should see a bunch of numbers separated by commas. This particular data format is called "NMEA" and is used for GPS data. The output will also include a description of what value is what and copying/pasting the string into a text editor might be easier to read! You should see the time, date, latitude, longitude, elevation in meters, and much more! You can check to see if the latitude and longitude position is accurate by searching your location in Google maps, right-clicking on the location, then clicking "What's here?" to see the lat/long values on the bottom.

To test out the web functionality, first enable GPRS by entering "G" then enter "w" (lower case) to read a webpage and enter "www.adafruit.com/testwifi/index.html" (the example). If you see the message, it works!

Now have fun with other commands!

NOTE: Currently many features are still being tested or under development. Stay tuned for the latest updates!