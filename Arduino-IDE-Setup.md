## Install Arduino IDE
If you haven't already, download and install the latest version of the Arduino IDE [here](https://www.arduino.cc/en/Main/Software).

## ESP8266 Arduino Setup
If you're going to use an ESP8266 copy and paste the following URL into File -> Preferences -> Additional Board Manager URLs: http://arduino.esp8266.com/stable/package_esp8266com_index.json

Then you can go into Tools -> Board -> Boards Manager and search for "esp8266 by ESP8266 Community" and install the package.

## ESP32 Arduino Setup
If you plan on using an ESP32 with the Arduino IDE, simply copy and paste the following URL into File -> Preferences -> Additional Board Manager URLs: https://dl.espressif.com/dl/package_esp32_index.json

Then you can go into Tools -> Board -> Boards Manager and search for "esp32 by Espressif Systems" and install the package.

## Installing Libraries

**NOTE**: On 11/2/22 the entire library moved from this repo to [a new repo](https://github.com/botletics/Botletics-SIM7000) under a different name ("Botletics-SIM7000") to comply with Arduino Library Manager specs and remove dependency from the Adafruit_FONA library so that they don't conflict if both installed. You can now install the Botltics-SIM7000 library via the Library Manager.

### Cellular Library
To download the Arduino library go to [the releases page](https://github.com/botletics/SIM7000-LTE-Shield/releases) and download the zip file of the latest release. Extract it to your Arduino IDE library location, which by default is C:\Users\YOUR_USERNAME\Documents\Arduino\libraries. **If you had previously installed the [Adafruit FONA library](https://github.com/adafruit/Adafruit_FONA) or variants of it, please save a copy of it elsewhere and delete it first** so that they don't conflict. Note that although the name of the library folder is "Botletics_SIMCom_Library_v1.x.x" the library itself will be "Adafruit_FONA" because this is an updated version of the Adafruit FONA library.

Alternatively, if you want to download the entire repo (including things like media, schematics, etc.) you can go to the [main page](https://github.com/botletics/NB-IoT-Shield) of this Github repo and on the right hand side click "Clone or download" and "Download ZIP"

[[https://github.com/botletics/NB-IoT-Shield/blob/master/Media/Github%20Download%20ZIP.png]]

### Temperature Sensor Library
If you want to use the temperature sensor you will also have to download the [Adafruit MCP9808 Library](https://github.com/adafruit/Adafruit_MCP9808_Library) by also clicking "Download ZIP" but this time you can extract the file directly to the Arduino libraries folder.

### Adafruit MQTT Library
For the "IoT_Example" sketch you might also need the [Adafruit MQTT library](https://github.com/adafruit/Adafruit_MQTT_Library) for MQTT with Adafruit IO

### Library Functions
It's recommended that you first go through the rest of the pages in this wiki to get a good hands-on understanding of how everything works, but once you become familiar with it feel free to check out [all the available library functions](https://github.com/botletics/SIM7000-LTE-Shield/wiki/Library-Functions) provided by this Arduino library.