**Device** class contains _Connect()_ and _Disconnect()_ for opening and closing devices.

```csharp
// Get device with serial number "DC000078A"
var myDevice = DeviceInformation.ListDevices().First(x => x.SerialNumber == "DC000078A");

// Open device
myDevice.Connect();

// Close device
myDevice.Disconnect();

```

“myDevice” variable holds the device information and provides methods to communicate with the device. To open the device, call _Connect()_ method and to close the device, use _Disconnect()_ method.
