## Overview
The LTE CAT-M/NB-IoT shield uses SIMCOM's SIM7000-series cellular modules, which are low-power modules that support the new LTE CAT-M1 and NB-IoT technology and also have integrated GNSS (GPS, GLONASS and BeiDou/Compass, Galileo, QZSS standards) for location tracking. There are multiple SIM7000-series modules that cater to different regions around the world: SIM7000A (American), SIM7000E (European), SIM7000C (Chinese), and SIM7000G (Global). The SIM7000G is the most versatile, and SIMCOM has officially decided to only sell the SIM7000G in place of the SIM7000A.

To use the shield, simply plug it into an Arduino, insert a compatible LTE CAT-M or NB-IoT SIM card, attach the dual LTE/GNSS antenna, and you're good to go! Below is a quick feature overview:

[[https://github.com/botletics/SIM7000-LTE-Shield/blob/master/Media/SIM7000%20Shield%20Annotated%20Diagram%20Production%20v5.jpg]]

Revision v6+ includes a pushbutton connected to the PWRKEY pin on the SIM7000 module to manually power it on and off, as well as an active GPS jumper setting:

[[https://github.com/botletics/SIM7000-LTE-Shield/blob/master/Media/SIM7000%20Shield%20v6%20Annotated%20Diagram.jpg]]

There's also the option to choose your own custom logic voltage level to use the board with other platforms like ESP8266, ESP32, Raspberry Pi, Arduino UNO R4 WiFi, and anything else you can think of!

You can [order the shield on Amazon.com](http://a.co/d/9I8XhHX)

All PCB design files and hardware are released under the [Creative Commons Attribution Share Alike 4.0 license](https://choosealicense.com/licenses/cc-by-sa-4.0/).

All other software is released under the [GNU General Public License v3.0](https://choosealicense.com/licenses/gpl-3.0/).

## Introduction

With the emergence of low-power IoT devices with cellular connectivity and the phase-out of 2G in 2020, the shift toward LTE left many people scrambling to find more relevant solutions, including many hobbyists using legacy 2G technology like the SIM800-series modules from SIMCOM. Although 2G and 3G modules are a great starting point, it's time to move forward... and thankfully, there's a lasting solution for IoT devices--the SIM7000 module from SIMCOM. The good news is that SIMCOM has made it easy to migrate from their 2G and 3G modules to the SIM7000-series which uses many of the same AT commands, thus minimizing the software development by miles!

## What is LTE CAT-M?

LTE CAT-M1 is considered the second-generation LTE technology and is lower-power and more suitable for IoT devices. NarrowBand IoT (NB-IoT) technology is a Low-Power Wide Area Network (LPWAN) technology specifically designed for low-power IoT devices. Both LTE CAT-M and NB-IoT are widely available in many locations. For IoT devices using radio technology (RF) there are several things to keep in mind:

- Power consumption
- Bandwidth
- Range
- Packet size (send lots of data)
- Cost

Each of these have tradeoffs; for example, large bandwidth allows devices to send lots of data (like your phone, which can stream YouTube!) but this also means it's very power-hungry. Increasing the range (the "area" of the network) also increase power consumption. In the case of NB-IoT, cutting down the bandwidth means that you won't be able to send much data, but for IoT devices shooting morsels of data to the cloud this is perfect! Hence, "narrow"-band technology, ideal for low-power devices with little amounts of data but still with long range (wide area)! Additionally, NB-IoT is designed for deeper building penetration which could be perfect for commercial IoT devices.

## SIM7000 LTE/NB-IoT Shield for Arduino

[[https://github.com/botletics/SIM7000-LTE-Shield/blob/master/Media/SIM7000%20Shield%20on%20Arduino%20Uno%20v5.jpg]]

This shield uses the SIM7000 module to give users cellular connectivity and positioning at the tip of their fingers! The shield also sports a high-accuracy MCP9808 I2C temperature sensor. Unlike many other products you'll find out there, this project is completely open source with extensive documentation, including schematics, Arduino library that supports other SIMCOM 2G/3G/LTE modules, tutorials, and a support forum. Tinker away! 🤓