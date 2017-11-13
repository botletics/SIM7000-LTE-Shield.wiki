## Install Arduino IDE
If you haven't already, download and install the latest version of the Arduino IDE [here](https://www.arduino.cc/en/Main/Software).

## Installing Libraries
To download the Arduino library go to the [main page](https://github.com/botletics/NB-IoT-Shield) of this Github repo and on the right hand side click "Clone or download" and "Download ZIP"

[[https://github.com/botletics/NB-IoT-Shield/blob/master/Media/Github%20Download%20ZIP.png]]

First extract the ZIP file to a convenient location (like your Desktop) then click the folder and you should see a folder called "Code"

[[https://github.com/botletics/NB-IoT-Shield/blob/master/Media/Folder%20Screenshot%201.png]]

Rename this "Code" folder to something like "LTE_Shield" or something descriptive (Note: don't use spaces! Also, this won't be the name of the library itself. The library will be called "Adafruit FONA Library" inside the Arduino IDE because that's what it's based on).

[[https://github.com/botletics/NB-IoT-Shield/blob/master/Media/Folder%20Screenshot%202.png]]

Copy and paste this entire folder into your Arduino IDE library location, which by default is C:\Users\{USERNAME}\Documents\Arduino\libraries. If you had the [Adafruit FONA library](https://github.com/adafruit/Adafruit_FONA) installed previously, delete it first, or save a copy elsewhere. Restart Arduino IDE.

## Set Baud Rate Example
Now it's time to get started with the initialization! Whenever you communicate with the SIM7000 you will need it to be powered with a LiPo battery (with a capacity of at least 500mAH) so go ahead and plug one into the JST connector!

In Arduino IDE navigate to File -> Examples -> Adafruit FONA Library -> FONA_LTE_setbaud and load the example sketch. Remember, the library itself is still called "Adafruit FONA Library", not "LTE_Shield" or whatever you named the folder containing the library.

[[https://github.com/botletics/NB-IoT-Shield/blob/master/Media/Arduino%20IDE%20Example%20Screenshot.png]]

Select the appropriate board under Tools -> Board. In most cases it will be the Arduino UNO:

[[https://github.com/botletics/NB-IoT-Shield/blob/master/Media/Arduino%20IDE%20Boards%20Screenshot.png]]

If you are using the Shield with as a standalone module (not as a shield) or with a board other than Arduino UNO, please check the pin definitions at the top of the code. Once you have confirmed everything, press upload to load the sketch to your board! Open the serial monitor (Tools -> Serial Monitor) to see the code do its trick! If it was successful you should see "FONA is OK" and it should print out the module's IMEI number at the bottom.