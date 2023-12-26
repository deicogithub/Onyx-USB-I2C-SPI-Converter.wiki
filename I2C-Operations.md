# I2C Master

## Set I2C Speed
I2C Master's bit rate can be set using the _SetSpeed()_ method contained in the I2C handle. Default bit rate of the I2C is set to 100kHz. _I2C_Speed_ enum contains defined bit rates for I2C. Currently three different speed options are available, 100kHz, 400kHz and 1MHz.

```csharp
 // Set I2C bit rate to 400 kHz
 myDevice.I2C.SetSpeed(I2C_Speed.I2C_Speed_400kHz, out var actualBitRateSet);
```

## Write Operation
Use the _MasterWrite()_ method to write data to I2C bus.

```csharp
// Find a specific device from the device list. If no device is found return.
var myDevice = DeviceInformation.ListDevices().FirstOrDefault(x => x.SerialNumber == "DC000007A");
if(myDevice is null) return;

// Open device
myDevice.Connect();

// Set operation mode to I2C/SPI mode.
myDevice.SetOperationMode(OperationMode.I2C_SPI);

// Set I2C bit rate to 400 kHz
myDevice.I2C.SetSpeed(I2C_Speed.I2C_Speed_400kHz, out var actualBitRateSet);

// I2C master write operation
byte[] txBytes = new byte[] { 0xFF, 0xFF, 0xFF };
var status = myDevice.I2C.MasterWrite(0x15, txBytes, out var writtenByteCount);
Console.WriteLine($"Number of bytes written is: {writtenByteCount}");

// I2C master read operation
byte[] rxBytes = Array.Empty<byte>();
status = myDevice.I2C.MasterRead(0x15, 3, out rxBytes, out var readByteCount);
Console.WriteLine($"Number of bytes read is: {readByteCount}");

// Close device
myDevice.Disconnect();
```

Above code block sends bytes inside the txBytes array to the slave device with the address of 0x15 (21 in decimal). Return value of this method is the number of bytes transmitted to the slave. User can also set the timeout of the operation using:

```csharp
var writtenByteCount = myDevice.I²C.MasterWrite(0x15, txBytes, 1000);
```


 