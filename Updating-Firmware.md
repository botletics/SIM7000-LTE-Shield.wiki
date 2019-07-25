**NOTE:** You will need a LiPo battery (preferably 1000mAH or greater capacity) in order to successfully complete the firmware update!
For those of you updating the SIM7000E module, it may be worth checking out [this post](https://github.com/botletics/SIM7000-LTE-Shield/issues/16).

## Check Current Firmware Version
- To check the current firmware version send the command "AT+CGMR" either via micro USB on the AT command port or via the AT command test example sketch. It should reply with the version number. For example, it might respond with "Revision:1351B01SIM7000A". The version number you are mostly interested about is "B01".

* As of 6/27/2018: Latest firmware version is 1351B05 for SIM7000E
* As of 10/25/2018: SIMCom combined SIM7000A-A and SIM7000A-V into a single SIM7000A version via firmware with 1351B03SIM7000A firmware

## Setup and Preparation
- The board can draw a lot of current during firmware updates so please attach a LiPo battery! You will not be able to update it otherwise.

- You should NOT connect an Arduino board to the shield while doing a firmware update because the Arduino might be running a sketch in the background. Regardless, it's just simply unecessary because you should have a LiPo battery connected anyway!

- In order to actually turn on the SIM7000 module you need to use a jumper wire and connect the PWRKEY pin to GND for less than half a second, then release. You should see the green PWR LED turn on after a few seconds.

- By now you should have followed [a previous tutorial](https://github.com/botletics/SIM7000-LTE-Shield/wiki/USB-Drivers) to install the drivers. Double-check to make sure you see the COM ports in Device Manager if you don't remember if you installed the drivers or not.

## Updating Firmware
- First of all, go to the [firmware folder on Github](https://github.com/botletics/SIM7000-LTE-Shield/tree/master/SIM7000%20Documentation/Firmware) to get the firmware file corresponding to your module (e.g., "1351B03SIM7000A" for a SIM7000A module). The file name indicates the firmware version number; for example, an older version might have "1351B01" at the beginning. Unzip the contents to a convenient location.

- Next, go to the [firmware updater tool folder on Github](https://github.com/botletics/SIM7000-LTE-Shield/tree/master/SIM7000%20Documentation/Firmware%20Updater%20Tool) and download all the files.

- Download [the firmware update files from Dropbox](https://www.dropbox.com/sh/bdthjyzuo0yq1fs/AAAVINFeEOG_kkYQxgH2_9Cda?dl=0) (the stuff was too large to upload on GitHub) and unzip the files.

- You should now have the "QPST Tool" as well as the "SIM7000 QDL V1.XX Only for Update" folders unzipped on your computer in the same location. Next, run the "setup.exe" file in the QPST Tool folder then run the "QPST.X.X.XXX.msi" file and follow the installation procedures.

- Now in the QDL tool folder, run "setup.exe" in the "Volume" folder. Go through the installer wizard and after installing you should be able to search for a tool called "sim7000 qdl v1.XX only for update" when you go to the Windows search menu (on Windows 10 simply type "sim7000" and you should see it appear; pin to Start if needed for convenience). Also, in the QDL tool folder you should see a user guide document. Follow the instructions in that document and you should be good to go!

NOTE: If you get the following prompt in the background after running the QDL tool, don't worry about it, the application should still work fine:

[[https://github.com/botletics/SIM7000-LTE-Shield/blob/master/Media/QDL%20Tool%20Windows%20Compatibility%20Prompt.PNG]]