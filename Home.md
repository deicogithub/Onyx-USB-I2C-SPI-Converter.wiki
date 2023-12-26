# Introduction
Onyx API allows interactions with the Onyx I²C/SPI Adapter through the FTDI’s D2XX drivers. D2XX drivers define a set of useful functions to communicate with a USB device. Onyx API is wrapped around these D2XX drivers to provide a developer friendly environment to develop user level applications.

This wiki provides explanation of the API objects to application developers. 

# Compatibility 
Onyx API is offered to users as 32-bit or 64-bit shared objects. 

## Windows
Onyx API is currently compatible with only 64-bit version of Windows 10. Compatibility for Windows OS will be extended in the future.
## Linux
Linux compatibility will be available in the future.

# Driver Installation
D2XX drivers are installed automatically with the Onyx Control Center setup. D2XX drivers can also be installed from the FTDI’s [website](https://ftdichip.com/drivers/d2xx-drivers/). As discussed in the compatibility section, only 64-bit version of API is available. Thus, 64-bit Windows driver must be installed. 

After installing the drivers, connected devices will be automatically seen under the Universal Serial Bus Controllers section in the device manager. Connected devices are named as USB Serial Converter currently. Device naming will be edited in the future.

Removing the driver can be performed through the device manager.
