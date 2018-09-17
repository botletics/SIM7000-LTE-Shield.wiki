You can also freely play with AT commands with the example sketch named "AT_Command_Test.ino". This sketch allows you to enter AT commands into the serial monitor and is great for seeing the module's responses to different commands!

**NOTE:** Perhaps an easier method (for Windows users) is to install the Windows drivers detailed in [this section](https://github.com/botletics/NB-IoT-Shield/wiki/SIM7000-USB-Drivers) and test AT commands by using the shield's micro USB port instead!

When using this sketch make sure the line "fona.begin(115200);" in setup() has the correct baud rate, otherwise you can't talk to the module to begin with! 115200 is the default so chance are it will work, and if you don't remember if you changed the baud rate try 4800.
- Make sure you have "No line ending" select at the bottom of the serial monitor
- The module should turn on by itself, but if you need it later you can type "ON" and press Enter. Do this if the module was off because you can't communicate with it otherwise!
- Test an AT command by entering "AT". You should receive an "OK" from the module. Then try something like "ATI" to get the module identification number.
- To turn off the module, type "OFF"
- To reset the module, press "RESET"
- In case you do anything super funky, type "FACTORY" to factory reset the module to start from scratch! Please note that this might reset the baud rate to 115200.
- To change the baud rate, type "BAUD<value>" where <value> is the baud rate. For example, if you want to switch to 4800 baud, enter "BAUD4800" and you should see it enter an AT command. This is useful if there's a baud rate mismatch and, say, your module is at 4800 but the default baud of the code is 115200. You can run the "BAUD4800" command to switch over to 4800 to communicate with the module.
- You can check the network registration with "AT+CREG?". What you want to see is "+CREG: 0,1"
- Next type "AT+CPSI?" to see the network you're connected to. It should be either LTE CAT-M1 or LTE CAT-NB! If it's connected to either of these, you're good to go!
- Have fun playing around with the AT commands! For detailed descriptions on each AT command, view the [AT command manual](https://github.com/botletics/NB-IoT-Shield/tree/master/SIM7000%20Documentation). If it makes things any easier, AT commands are not case sensitive!

When you type the commands it should look something like this:

[[https://github.com/botletics/NB-IoT-Shield/blob/master/Media/AT%20Command%20Test.PNG]]

The asterisks (***) indicate debug text and arrows (-->) indicate AT commands being sent to the module. Everything else is responses from the module.

## Useful AT Commands
You should always check the [AT command manual](https://github.com/botletics/SIM7000-LTE-Shield/tree/master/SIM7000%20Documentation/Technical%20Documents) for more info about the following AT commands! This is by no means a comprehensive list and I've just listed some potentially-useful ones. If you're having trouble getting connected to a network to begin with, please see [this page](https://github.com/botletics/SIM7000-LTE-Shield/wiki/Connecting-to-Network)

### Factory Reset
If you happen to do something super weird and can't remember the configuration it was in before, you can use the command "AT&F0" to factory reset the module and save yourself from impending doom.

### Get Network Info
You can see the "AT+CPSI?" to see some really cool info like the mode you're using (CAT-M1, NB-IoT, etc), as well as the cellular band and all sorts of other stuff. This is included in the "1" command in the LTE_Demo code.

### Check network name
With the "AT+COPS?" command you can check the name of the cell carrier and mode of operation. For my Hologram SIM card it was "Verizon Wireless Hologram". This is also included in the "1" command in the LTE_Demo code.

### See list of networks
To view the list of network your module sees, use "AT+COPS=?" (note: this might take some time to run). This will bring up a list of networks and their network codes. You can then connect to a network manually.

### Set GSM/LTE Preference
You can choose to use only GSM, only LTE, or both, or an automatic mode with the "AT+CNMP=<mode>" command.

### Set CAT-M/NB-IoT Preference
You can choose to set the preferred mode of operation to LTE CAT-M only, NB-IoT only, or both CAT-M and NB-IoT with the "AT+CMNB=<mode>" command

### Set Band Preference
You probably won't have to use this, but for power users you can customize the band preference with the "AT+CNBP=<mode>,<lte_mode>" command.

### Configure CAT-M or NB-IoT Band
You can also lock in the operating bands of the module with "AT+CBANDCFG" command.

### Check Network System Mode
It might be helpful to check the current system mode (GSM/EGPRS/CAT-M1/NB-IoT) using the "AT+CNSMOD?" command.

### Check firmware version
Use "AT+CGMR" to check the firmware version. "B01" is the first version.