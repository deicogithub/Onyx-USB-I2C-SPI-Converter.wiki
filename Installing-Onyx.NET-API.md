Onyx .NET API is a library for communicating with DEICO Onyx I²C/SPI Adapters. Onyx .NET API is developed in .NET Standard 2.0 to provide portability. API is developed using the principles of object-oriented programming to reduce complexity and increase efficiency. Details of device communication is abstracted to provide a user-friendly development environment to developers. 

# Dependencies
Onyx.NET API depends on the FTDI's FTD2XX library. This library is installed along with the Onyx.NET API while creating a project.

# Installation
1. Download Onyx.NET NuGet package from [releases](https://github.com/deicogithub/Onyx-USB-I2C-SPI-Converter/releases/tag/v2.0.1).
2. Copy the downloaded NuGet package into a known folder. 
3. Create your project in Visual Studio
4. Go to "Manage NuGet Packages" page for your project.

![image](https://github.com/deicogithub/Onyx-USB-I2C-SPI-Converter/assets/119318958/324b21ad-6862-4998-9548-9e88876415c2)


5. Click on the gear icon to add a local package source.

![image](https://github.com/deicogithub/Onyx-USB-I2C-SPI-Converter/assets/119318958/f9eb15b5-1bb6-4964-9f08-cbbe9a9c2ee1)

6. Add a new package source, give it a name and set its source to the directory of the Onyx.NET NuGet package

![image](https://github.com/deicogithub/Onyx-USB-I2C-SPI-Converter/assets/119318958/72830721-3d0c-49ea-95c5-abba5fa48431)

7. Then set "Package Sources" to "All" and refresh.
8. Find Onyx.NET in the package list and install it.

![image](https://github.com/deicogithub/Onyx-USB-I2C-SPI-Converter/assets/119318958/f89d8e22-5193-4aa5-b494-ca9027bbb612)
