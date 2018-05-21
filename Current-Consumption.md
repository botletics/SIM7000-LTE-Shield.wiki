Here we'll attempt to document the current consumption, which is by far the most important aspect of low-power IoT design. As you might know, cellular is usually very power-hungry and can draw much more than desired, but in this case we're using the low-power LTE CAT-M and NB-IoT standards which are optimized for IoT, so the numbers look a lot more impressive than 2G, 3G, or traditional 4G LTE.

## Hardware Setup
In this tutorial we'll be testing a [Botletics SIM7000A shield](https://www.botletics.com/products/sim7000-shield) operating in the United States on the Verizon LTE CAT-M1 network. NB-IoT theoretically draws even less power so these numbers should be a good benchmark for your reference.

For current measurements we'll be using an official EEVBlog uCurrent GOLD precision multimeter in conjunction with a Sigilent SDS1052DL+ oscilloscope to measure current consumption as a function of time in various operating modes. An official Arduino-brand Arduino Uno R3 (SMD type) was used for testing, and jumper wires (about 8 inches long) were used to connect GND, SCL/SDA, pins 6 (PWRKEY), 10-11 (TX/RX), and the 5V rail on the Arduino went from the Arduino to the uCurrent GOLD, then from the other side of the uCurrent to the SIM7000 shield. The output voltage of the uCurrent was then probed by the oscilloscope. The Arduino was powered via USB without any external power supply on the barrel jack.

## Theoretical Values
The following numbers are the current consumption levels that are listed by datasheets for the various components on the board:

### SIM7000
The numbers below are from the [hardware design document](https://github.com/botletics/SIM7000-LTE-Shield/blob/master/SIM7000%20Documentation/Technical%20Documents/SIM7000%20Hardware%20Design_V1.03.pdf):
* Minimum functionality mode (RF + SIM + USB + serial disabled): 
* Flight mode (RF disabled, USB + serial functional):
* Power Saver Mode (PSM) mode: 9uA
* Powered off: 7uA
* Sleeping: 1mA
* Idling on LTE mode: 11mA
* GNSS active: 30mA
* LTE data (on LTE band B12): 167mA @ 23dbm, 109mA @ 10dbm

### Temperature Sensor
The [MCP9808 datasheet](http://ww1.microchip.com/downloads/en/DeviceDoc/25095A.pdf) says the following:
* Operating: 200uA
* Shutdown: 0.1uA

## Measured Values
Below are the measured values while connected to the AT&T LTE CAT-M1 network (LTE band 12):
* Connected to AT&T LTE CAT-M1 network, idle: 
* Temperature sensor disabled: 
* Connected to network + GPS enabled:
* Minimum functionality mode (AT+CFUN=0):
* Powered off (AT+CPOWD=1 or pulsing PWRKEY): 
* Sending data to dweet.io: 