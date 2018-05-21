Here we'll attempt to document the current consumption, which is by far the most important aspect of low-power IoT design. As you might know, cellular is usually very power-hungry and can draw much more than desired, but in this case we're using the low-power LTE CAT-M and NB-IoT standards which are optimized for IoT, so the numbers look a lot more impressive than 2G, 3G, or traditional 4G LTE.

## Tested Hardware
In this tutorial we'll be testing a [Botletics SIM7000A shield](https://www.botletics.com/products/sim7000-shield) operating in the United States on the Verizon LTE CAT-M1 network. NB-IoT theoretically draws even less power so these numbers should be a good benchmark for your reference.

For current measurements we'll be using an official EEVBlog uCurrent GOLD precision multimeter in conjunction with a Sigilent SDS1052DL+ oscilloscope to measure current consumption as a function of time in various operating modes.

## Theoretical Values
The following numbers are the current consumption levels that are listed by datasheets for the various components on the board:

### SIM7000
The numbers below are from the datasheet:
* Minimum functionality mode (RF + SIM + USB + serial disabled): 
* Flight mode (RF disabled, USB + serial functional):
* Power Saver Mode (PSM) mode: 9uA
* Powered off: 7uA
* Sleeping: 1mA
* Idling on LTE mode: 11mA
* GNSS active: 30mA

### Temperature Sensor
The [MCP9808 datasheet](http://ww1.microchip.com/downloads/en/DeviceDoc/25095A.pdf) says the following:
* Operating: 200uA
* Shutdown: 0.1uA

## Measured Values
Below are the measured values while connected to the AT&T LTE CAT-M1 network (EUTRAN band 12):
* Connected to AT&T LTE CAT-M1 network: ~40mA (mean)
* 