Here I'll attempt to concisely describe all available Arduino functions provided by the library, categorized by function. Each function should be preceded by the class "fona". For example, "fona.begin(115200)" or "fona.type()".

The reason everything is still named "FONA" is because this library is based on [Adafruit's FONA library](https://github.com/adafruit/Adafruit_FONA) and it makes everything easier for users of Adafruit's library to transition to this one without any issues.

NOTE: All the functions below can be modified in the Adafruit_FONA.cpp and Adafruit_FONA.h library files.

## fona.begin()
### Description
This function begins serial (UART) communication with the module and works for all SIMCom modules. You must set up the serial context with the correct baud rate before using this command, whether software or hardware serial.
### Syntax
fona.begin(port)
### Parameters
**port**: This can either be a software serial or hardware serial port which is used for UART communication with the modem.
### Returns
- True if initialization was successful
- False if initialization failed (timed out)
### Example
```
#include "Adafruit_FONA.h" // https://github.com/botletics/SIM7000-LTE-Shield/tree/master/Code
#include <SoftwareSerial.h>

#define FONA_TX 10 // Microcontroller RX, module TX
#define FONA_RX 11 // Microcontroller TX, module RX

SoftwareSerial fonaSS = SoftwareSerial(FONA_TX, FONA_RX);
SoftwareSerial *fonaSerial = &fonaSS;

Adafruit_FONA_LTE fona = Adafruit_FONA_LTE(); // Instantiate FONA LTE class

void setup() {
  fonaSS.begin(115200); // Default SIM7000 shield baud rate

  Serial.println(F("Configuring to 9600 baud"));
  fonaSS.println("AT+IPR=9600"); // Set baud rate
  delay(100); // Short pause to let the command run
  fonaSS.begin(9600);
  if (! fona.begin(fonaSS)) {
    Serial.println(F("Couldn't find FONA"));
    while (1); // Don't proceed if it couldn't find the device
  }
}

void loop() {}
```