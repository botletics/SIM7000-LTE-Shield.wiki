For those of you who would like to know where the shield is tested to work, check this out! If you get it working, please email me at botletics 'at' gmail.com, especially if you got it working in a different location than those in this list! Also, if you would like to share a project you've done using this shield, please do share to be included in the running list of projects!

In an attempt to provide more detailed info, if you would like to contribute, please copy/paste, fill out, and email the following form to me so I can add it here:

- **Version**: SIM7000A/C/E/G?
- **Country**: Should be pretty clear
- **Name of SIM card**: For example, "Hologram global SIM card"
- **Link to buy it**: For example, https://hologram.io/iot-sim-card/
- **SIM card APN**: For example, "hologram" or Auto (AT+CAPNMODE=0) and username/password if applicable
- **Connected Network**: For example, "Verizon LTE CAT-M1 network, Band 13" or "Vodafone NB-IoT network". Use AT+CPSI? and AT+COPS? to check this.

Your feedback is greatly appreciated!

## SIM7000A Version
- United States: Works all over the United States with the Hologram SIM card on both Verizon and AT&T LTE CAT-M1 networks. Also works with the [AT&T Trio SIM card](https://marketplace.att.com/products/trio-sim-trial) as well as the Freedom Pop and Straight Talk SIM cards (see [this person who tested them](https://thealaskalinuxuser.wordpress.com/2019/05/16/testing-other-sim-cards-with-the-arduino-lte-shield-from-botletics/)).
- Canada: Works on Telus and Bell's LTE CAT-M networks using their CAT-M SIM cards
- I can't wait to test it on the T-Mobile NB-IoT network which should be launching soon!

## SIM7000E Version
- Australia: Works on Telstra network on B28 CAT-M. Waiting for results for B1 and B3 and NB-IoT
- Netherlands: Works with Vodafone NB-IoT SIM card and T-Mobile NB-IoT SIM card with UDP IP data connectivity
- Spain: Works on Telefonica 2G network and Vodafone NB-IoT
- Sweden: Sends data via HTTP on GSM network. Works on Telia, Tele2/Comviq and Hallon/tre on NB-IoT
- Norway: Works on GSM network!
- Taiwan: Works with local Taiwanese SIM card
- Turkey: Connects to Turk Telekom 2G network with Hologram SIM card. Waiting for feedback on NB-IoT.
- Germany: Works on NB-IoT with the [1NCE IoT SIM card](https://1nce.com/) and the [Hologram SIM](https://hologram.io/iot-sim-card/) works on 2G ("Vodafone 2G network", but Telekom and O2 are also marked as available), and also with the [Congstar Prepaid Wie ich will](https://www.congstar.de/prepaid/) on 2G (APN="internet.telekom", user="congstar", pass="cs" and connected network is "Telekom 2G network"; Congstar is a subbrand of 
Telekom with cheaper prices but no LTE support)
- Belgium: Works on the NB-IoT network with the orange.allthingstalk SIM card
- Switzerland: Confirmed to work with "[m2m for business SIM card](https://www.swisscom.ch/de/business/enterprise/angebot/iot.html) (available only on request)" with APN "swisscom-test.m2m.ch". Connected networks: "Swisscom LTE CAT-M1 network" and "Swisscom NB-IoT network" (B20)
- Singapore: 
- Finland: 
- Denmark: 
- Hungary:
- Bolivia: 
- United Kingdom: 
- New Zealand: 
- France: 

## SIM7000C Version
- Singapore: Works on LTE CAT-M1 with Telco SIM card
- China: 
- Hong Kong: 
- Japan: 
- Australia: 
- South Africa: 
- South Korea: 
- India: 

## SIM7000G Version
This version should work in any place where the SIM7000A/C/E versions operate, but let's document it anyway!

- United States: Works great on either Verizon or AT&T LTE CAT-M1 networks, just like SIM7000A. Also can connect to GSM!
- Canada: Works on the Rogers LTE-M network in Vancouver with the Hologram SIM card. 2G also works.
- Australia: Works great on Telstra network
- Malaysia:
- Bolivia:
- China:
- Mexico:
- Norway:

## 3rd-Party Projects using Botletics SIM7000 Shield
- "Bone Phone" by AlaskaLinuxUser ([learn more](https://thealaskalinuxuser.wordpress.com/?s=lte))
- Raspberry Pi with SIM7000 by "Jimeno" ([see demo video in Spanish](https://www.youtube.com/watch?v=n6UZFMUlyvQ))