# DEPRECATED
*As of version 1.2, the installers contain the necessary drivers and instructions for driver installation.  There is no need to follow these instructions for version 1.2 and later.*

This is a guide to install the appropriate drivers on your desired platform for the FreshRoastSR700 coffee roaster.

## Windows
The original application provided from the manufacturer should be installed as it includes the necessary drivers. The original application can be found [here](http://homeroastingsupplies.com/product/fresh-roast-sr700/). Third-party drivers for Windows can be found [here](http://www.wch.cn/download/CH341SER_ZIP.html)

## Mac
There is currently poor driver support for the FreshRoastSR700 and Mac. Although Openroast will run on most versions of OS X, not all versions have decent driver support. The supplied driver with Openroast releases are not supported by Openroast and will NOT work on El Capitan. The supplied driver can also be found [here](http://www.wch.cn/download/CH341SER_MAC_ZIP.html). For Yosemite, driver signing will have to be disabled to allow the supplied driver to work. This is not recommended as it allows other drivers to be run without requiring them to be signed by their developers. There are [paid drivers](https://mac-usb-serial.com/) available that are signed, but they do not allow full functionality of Openroast. Below are the steps to get the drivers working on OS X Yosemite.

1. Download, unzip, and install the package named Mac_Driver.zip
2. Open up terminal and run the following code to disable driver signing (again, this is not recommended) ```sudo nvram boot-args="kext-dev-mode=1"```
3. Reboot

## Linux
Linux should already have the necessary drivers installed by default.