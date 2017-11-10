## Pinouts
The LTE Shield 

## Power Pins
The LTE Shield relies on a LiPo battery to power the SIM7000 module. The LiPo battery is charged via the 5V rail on the Arduino that the shield is attached to. However, if you don't plan on plugging the shield into an Arduino board you can use it as a standalone module by connecting 

## Logic Pins

## Other Pins

## LED's
The LTE Shield has LED's for the LiPo charging and the SIM7000 module:
- **Battery Charging** - This red LED (labeled "CHG") is on when the LiPo battery is being charged via the Arduino's 5V derived from the USB port
- **Charging Done** - This green LED (labeled "DONE") turns on when a LiPo battery is plugged in and fully charged
- **SIM7000 Power** - This green LED (labeled "PWR") indicates the power state of the SIM7000 module. Just because this LED is off doesn't mean that the module doesn't have power, because you can command the SIM7000 to shut down.
- **Network Status** - This blue LED indicates the cellular network connection status. Per the SIM7000 Hardware Design Document, 64ms ON/800ms OFF indicates no connection, 64ms ON/3000ms OFF indicates registered to network, 64ms ON/300ms OFF indicates transmission of data, and OFF indicates power-off or power-saving mode.