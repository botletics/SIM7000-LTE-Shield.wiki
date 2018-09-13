## Install Arduino IDE
If you haven't already, download and install the latest version of the Arduino IDE [here](https://www.arduino.cc/en/Main/Software).

## Installing Libraries
### Cellular Library
To download the Arduino library go to the [main page](https://github.com/botletics/NB-IoT-Shield) of this Github repo and on the right hand side click "Clone or download" and "Download ZIP"

[[https://github.com/botletics/NB-IoT-Shield/blob/master/Media/Github%20Download%20ZIP.png]]

First extract the ZIP file to a convenient location (like your Desktop) then click the folder and you should see a folder called "Code"

[[https://github.com/botletics/NB-IoT-Shield/blob/master/Media/Folder%20Screenshot%201.png]]

Rename this "Code" folder to something like "Adafruit_FONA_Library" (since this is an updated version of the Adafruit FONA library) or "SIMCom_Cellular_Library" or something descriptive (Note: don't use spaces! Also, this won't be the name of the library itself. The library will be called "Adafruit FONA Library" inside the Arduino IDE because that's what it's based on).

[[https://github.com/botletics/NB-IoT-Shield/blob/master/Media/Folder%20Screenshot%202.png]]

Copy and paste this entire folder into your Arduino IDE library location, which by default is C:\Users\YOUR_USERNAME\Documents\Arduino\libraries. **If you had previously installed the [Adafruit FONA library](https://github.com/adafruit/Adafruit_FONA) or variants of it, please delete it first** or save a copy elsewhere so that they don't conflict. Restart Arduino IDE.

### Temperature Sensor Library
If you want to use the temperature sensor you will also have to download the [Adafruit MCP9808 Library](https://github.com/adafruit/Adafruit_MCP9808_Library) by also clicking "Download ZIP" but this time you can extract the file directly to the Arduino libraries folder.

### Adafruit MQTT Library
For the "IoT_Example" sketch you might also need the [Adafruit MQTT library](https://github.com/adafruit/Adafruit_MQTT_Library) for MQTT with Adafruit IO