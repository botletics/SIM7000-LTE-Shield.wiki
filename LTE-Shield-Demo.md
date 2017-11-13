Go back to File -> Examples -> Adafruit FONA Library but choose the "FONAtest" example sketch. Again, make sure the pin definitions are correct. Upload this sketch and open the serial monitor! It should communicate with the LTE module, print out the IMEI number and print a big list of options for you to test. By default the serial monitor baud rate should be set to 115200 and you will need to choose "Both NL and CR" (newline and carriage return) in order to send the commands properly. At the top of the serial monitor simply enter the letter of the function you want to test and press enter (or click "Send" at the top right of the serial monitor).

[[https://github.com/botletics/NB-IoT-Shield/blob/master/Media/Serial%20Monitor%20Settings.PNG]]

Try a command like "b" (without quotes) and you should get the battery voltage and percentage!

[[https://github.com/botletics/NB-IoT-Shield/blob/master/Media/FONAtest%20Batt%20Example.PNG]]

Pretty cool huh? Now have fun with the other commands!

NOTE: Currently many features are still being tested or under development. Stay tuned for the latest updates!