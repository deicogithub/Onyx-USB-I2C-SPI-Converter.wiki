# Get Device List

```csharp
using onyx_dotnet_api;

var numberOfConnectedDevices = DeviceInformation.GetNumberOfConnectedDevices();
var deviceList = DeviceInformation.ListDevices();

```

onyx_dotnet_api namespace contains DeviceInformation static class, which is used to read information of the available devices. GetNumberOfConnectedDevices() method gets the number of devices connected to the computer. 

After calling GetNumberOfConnectedDevices(), device information is updated and ListDevices() method can be called to get the list of available devices. See API reference for details of methods.

Available devices are returned as IEnumerable and device information can be printed on screen using a loop.

```csharp
foreach (var device in deviceList)
{
    Console.WriteLine($"Device description   : {device.Description}");
    Console.WriteLine($"Device id            : {device.Id}");
    Console.WriteLine($"Device serial number : {device.SerialNumber}");
    Console.WriteLine($"Device status        : {device.DeviceConnectionStatus}");
    Console.WriteLine($"------------------------------------------------------");
}
```

Output of this code is:

![image](https://github.com/deicogithub/Onyx-USB-I2C-SPI-Converter/assets/119318958/4b070311-53eb-483f-ba89-8409b5d38789)



