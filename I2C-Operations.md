# I2C Master

## Set I2C Speed
I2C Master's bit rate can be set using the `SetSpeed()` method contained in the I2C handle. Default bit rate of the I2C is set to 100kHz. `I2C_Speed` enum contains defined bit rates for I2C. Currently three different speed options are available, 100kHz, 400kHz and 1MHz. `actualBitRateSet` variable returns the set bit rate.

```csharp
 // Set I2C bit rate to 400 kHz
 myDevice.I2C.SetSpeed(I2C_Speed.I2C_Speed_400kHz, out var actualBitRateSet);
```

## Write Operation
Use the `MasterWrite()` method to write data to I2C bus.

```csharp
// I2C master write operation
byte[] txBytes = new byte[] { 0xFF, 0xFF, 0xFF };
var status = myDevice.I2C.MasterWrite(0x15, txBytes, out var writtenByteCount);
Console.WriteLine($"Number of bytes written is: {writtenByteCount}");
```

Above code block sends bytes inside the `txBytes` array to the slave device with the address of 0x15 (21 in decimal). `writtenByteCount` variable returns written number of bytes. 

User can also set the timeout of the operation using:
```csharp
var writtenByteCount = myDevice.I²C.MasterWrite(0x15, txBytes, 1000);
```

## Read Operation
A similar code block can be used to read from the slave device.

```csharp
// I2C master read operation
byte[] rxBytes = Array.Empty<byte>();
status = myDevice.I2C.MasterRead(0x15, 3, out rxBytes, out var readByteCount);
Console.WriteLine($"Number of bytes read is: {readByteCount}");
```
This method takes the slave address and number of bytes to read as parameters. After reading data, it stores the received bytes to the `rxBytes` object. `readByteCount` variable returns the number of bytes read.

# I2C Slave

## Enable & Disable Slave
I²C slave can be enabled using the `SlaveEnable()` method. Following code configures the device as an I²C slave with address 45. 

```csharp
// Enable I²C slave with the address 45
myDevice.I²C.SlaveEnable(45);
```

To disable the I²C slave use the `SlaveDisable()` method.

```csharp
// Disable I²C slave
myDevice.I²C.SlaveDisable();
```

## Slave Response
I²C slave response can be set using the `SlaveSetResponse()` method. **Slave response must be set after enabling the slave.**

```csharp
// Set slave response
byte[] slaveResponse = new byte[] {0xAA, 0xBB, 0xCC};
var status = myDevice.I2C.SlaveSetResponse(slaveResponse, out var setSlaveResponseLength);
```

Above example sets the slave response to the given byte array. Maximum slave response length is 2KB (2048 bytes).  `setSlaveResponseLength` variable returns the set slave response length.

## Asynchronous Slave Operation
After enabling the I²C slave, slave device reads and stores incoming data. To check if there is any available data exists in the device memory, `AsyncPoll()` method can be used. This method returns an object of `AvailableAsyncData`. This struct holds size of the data received by the slave devices. 

Following example enables the I²C slave and waits for 5 seconds. If any data is transmitted to or received from the slave device, corresponding API methods are called to read the slave transaction information.

```csharp
// Create AvailableAsyncData struct
AvailableAsyncData availableAsyncData = new AvailableAsyncData();

// Call AsyncPoll periodically to check if any data is arrived or written to the master
// User can set the period as desired but too small period may cause connection loss
var task = Task.Run(() =>
{
    Console.WriteLine("Waiting for data...");
    // AnyData() returns true if there is available data
    while (!availableAsyncData.AnyData())
    {
        // Poll data
        status = myDevice.AsyncPoll(out availableAsyncData);
        Thread.Sleep(100);
    }
});
```

Then user can set timeout of this task using the `task.Wait()` method. Following code waits for 5 seconds, which means slave is active for 5 seconds. If a write or read operation is performed on the slave in this duration, listener task exits and reads the available data using the `AsyncPoll()` method. `AvailableAsyncData` struct contains asynchronous data information. `AvailableI2CsReadBytes` stores the number of bytes received by the slave, where `AvailableI2CsWriteBytes` stores the number of bytes transmitted by the slave.

Use the `SlaveRead()` method to obtain received data. User must provide the slave address of the I²C device and length to this method.

**Note: If user does not read all of the available data in the device memory, remaining data is still available in the memory.**

If slave transmitted data, use the `SlaveWriteStats()` to obtain the number of bytes written by the slave.

```csharp
// Wait 5 seconds for slave operation. 
// If operation times out, it means no data arrived to the I2C slave.
if (task.Wait(5000))
{
    // Slave received or transmitted data
    var receivedByteCount = availableAsyncData.AvailableI2CsReadBytes;
    var transmittedByteCount = availableAsyncData.AvailableI2CsWriteBytes;

    // Check received data count
    if (receivedByteCount > 0)
    {
        byte[] slaveRxBytes = new byte[receivedByteCount];
        status = myDevice.I2C.SlaveRead(45, receivedByteCount, out slaveRxBytes, out var actualReadByteCount);
        Console.WriteLine($"Slave received {actualReadByteCount} bytes of data");
        foreach (var rxByte in slaveRxBytes)
        {
            Console.Write(Convert.ToString(rxByte, 16) + " ");
        }
    }

    // Check transimtted data count
    if (transmittedByteCount > 0)
    {
        status = myDevice.I2C.SlaveWriteStats(out var writtenByteCount);
        Console.WriteLine($"Write stats: {writtenByteCount}");
    }
}
else
{
    Console.WriteLine($"Timeout! ");
}
```

