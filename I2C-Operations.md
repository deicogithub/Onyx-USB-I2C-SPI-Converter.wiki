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

## Read Operation
A similar code block can be used to read from the slave device.

```csharp
byte[] rxBytes = Array.Empty<byte>();
var readByteCount = myDevice.I²C.MasterRead(0x15, 3, out rxBytes);
```
This method takes the slave address and number of bytes to read as parameters. After reading data, it stores the received bytes to the _rxBytes_ object. Return value is the number of bytes read.

# I2C Slave

## Enable & Disable Slave
I²C slave can be enabled using the _SlaveEnable()_ method. Following code configures the device as an I²C slave with address 45. 

```csharp
// Enable I²C slave with the address 45
myDevice.I²C.SlaveEnable(45);
```

To disable the I²C slave use the _SlaveDisable()_ method.

```csharp
// Disable I²C slave
myDevice.I²C.SlaveDisable();
```

## Slave Response
I²C slave response can be set using the SlaveSetResponse() method. **Slave response must be set after enabling the slave.**

```csharp
// Set slave response
byte[] slaveResponse = new byte[] {0xAA, 0xBB, 0xCC};
var setSlaveResponseLength = myDevice.I²C.SlaveSetResponse(slaveResponse);
```

Above example sets the slave response to the given byte array. Maximum slave response length is 2KB (2048 bytes).  This method returns the set slave response length.

## Asynchronous Slave Operation
After enabling the I²C slave, slave device reads and stores incoming data. To check if there is any available data exists in the device memory, _AsyncPoll()_ method can be used. This method returns an object of _AvailableAsyncData_. This struct holds size of the data received by the slave devices. 

Following example enables the I²C slave and waits for 5 seconds. If any data is transmitted to or received from the slave device, corresponding API methods are called to read the slave transaction information.

```csharp
// Create AvailableAsyncData struct
AvailableAsyncData availableAsyncData = new AvailableAsyncData();

// Call AsyncPoll periodically to check if any data is arrived or written to the master
// User can set the period as desired but small period may cause timeout
var task = Task.Run(() =>
{
    Console.WriteLine("Waiting for data...");
    // AnyData() returns true if there is available data
    while (!availableAsyncData.AnyData())
    {
        // Poll data
        availableAsyncData = myDevice.AsyncPoll();
        Thread.Sleep(100);
    }
});
```

Then user can set timeout of this task using the `task.Wait()` method. Following code waits for 5 seconds, which means slave is active for 5 seconds. If a write or read operation is performed on the slave in this duration, listener task exits and reads the available data using the _AsyncPoll()_ method. _AvailableAsyncData_ struct contains asynchronous data information. AvailableI2CsReadBytes stores the number of bytes received by the slave, where AvailableI²CsWriteBytes stores the number of bytes transmitted by the slave.

Use the _SlaveRead()_ method to obtain received data. User must provide the slave address of the I²C device and length to this method.

**Note: If user does not read all of the available data in the device memory, remaining data is still available in the memory.**

If slave transmitted data, use the SlaveWriteStats() to obtain the number of bytes written by the slave.

```csharp
// Wait 5 seconds for slave operation. 
// If operation times out, it means no data arrived to the I²C slave.
if (task.Wait(5000))
{
    // Slave received or transmitted data
    var receivedByteCount = availableAsyncData.AvailableI²CsReadBytes;
    var transmittedByteCount = availableAsyncData.AvailableI²CsWriteBytes;

    // Check received data count
    if (receivedByteCount > 0)
    {
        byte[] slaveRxBytes = new byte[receivedByteCount];
        var actualReadByteCount = myDevice.I²C.SlaveRead(45, receivedByteCount, out slaveRxBytes);
        Console.WriteLine($"Slave received {actualReadByteCount} bytes of data");
        foreach (var rxByte in slaveRxBytes)
        {
            Console.Write(Convert.ToString(rxByte, 16) + " ");
        }
    }

    // Check transimtted data count
    if (transmittedByteCount > 0)
    {
        var writtenByteCount = myDevice.I²C.SlaveWriteStats();
        Console.WriteLine($"Write stats: {writtenByteCount}");
    }
}
else
{
    Console.WriteLine($"Timeout! ");
}
```

