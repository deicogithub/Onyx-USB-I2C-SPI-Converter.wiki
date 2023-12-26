# SPI Configuration
SPI mode can be configured using the `SetConfig()` method. This method takes SPI polarity and SPI phase as arguments. See `SPI_Polarity` and `SPI_Phase` enumerations in the API reference for details. Following example sets the SPI mode to default values. Data is sampled at the rising edge and shifted out on the falling edge.

```csharp
// Configure SPI mode
myDevice.SPI.SetConfig(SPI_Polarity.POLARITY_RISING_FALLING, SPI_Phase.PHASE_SAMPLE_SETUP);
```

# SPI Master Operations

## Bit Rate 
SPI master’s bit rate can be set using the `SetSpeed()` method. See `SPI_Speed` enumeration in the API reference for details. Following example sets the SPI speed to 1.6MHz.

```csharp
// Set SPI bit rate to 400 kHz
myDevice.SPI.SetSpeed(SPI_Speed.SPI_Speed_1600kHz, out var actualSetSpeed);
```

## Master Exchange Operation
SPI master write and read operation is performed using a single method. `MasterExchange()` method transmits data and stores the received data into the `rxBytes` parameter. If user wants to read data, `txBytes` array elements can be set to “0” (null character).  

```csharp
// SPI master exchange operation
byte[] txBytes = new byte[] { 0xFF, 0xFF, 0xFF };
byte[] rxBytes = Array.Empty<byte>();

// Send exchange command
// First parameter of the MasterExchange() method is the slave select pin number.
// It is currently not supported, only 1 slave select pin is available.
var status = myDevice.SPI.MasterExchange(0, txBytes, out rxBytes, txBytes.Length, out var exchangedByteCount);

// Print exchanged byte count
Console.WriteLine($"Number of bytes exchanged is: {exchangedByteCount}");

// Print received data
Console.Write($"Received data: ");
foreach (var rxByte in rxBytes)
{
    Console.Write(Convert.ToString(rxByte, 16) + " ");
}
```

Above examples exchanges three bytes with an SPI slave device. First parameter of the `MasterExchange()` method is the slave select pin number. It is currently not supported and only one slave select pin is available. Thus, user must set this parameter to zero.

# SPI Slave Operations
SPI slave response can be set using the `SlaveSetResponse()` method. Slave response must be set after enabling the slave.

## Enable & Disable Slave
To enable and disable the SPI slave, use `SlaveEnable()` and `SlaveDisable()` methods. 

```csharp
// Enable SPI slave 
myDevice.SPI.SlaveEnable();

// Disable SPI slave
myDevice.SPI.SlaveDisable();
```

## Set Slave Response
SPI slave response can be set using the `SlaveSetResponse()` method. **Slave response must be set after enabling the slave.**

```csharp
// Enable SPI slave
myDevice.SPI.SlaveEnable();

// Set slave response
byte[] slaveResponse = new byte[] {0xAA, 0xBB, 0xCC};
var status = myDevice.SPI.SlaveSetResponse(slaveResponse , out var setSlaveResponseLength);
Console.WriteLine($"Slave response length: {setSlaveResponseLength}");
```

Above example sets the slave response to the given byte array. Maximum slave response length is 2KB (2048 bytes). Set slave response length is returned with the `setSlaveResponseLength` variable.

## Asynchronous Slave Operation
After enabling the SPI slave, slave device reads and stores incoming data. To check if there is any available data exists in the device memory, `AsyncPoll()` method can be used. This method returns an object of `AvailableAsyncData`. This struct holds size of the data received by the slave devices. 

Following example enables the SPI slave and waits for 5 seconds. If any data is transmitted to or received from the slave device, corresponding API methods are called to read the slave transaction information. Then user can set timeout of this task using the `task.Wait()` method. Following code waits for 5 seconds, which means slave is active for 5 seconds. If a write or read operation is performed on the slave in the duration, listener task exits and reads the available data using the `AsyncPoll()` method. `AvailableAsyncData` struct contains asynchronous data information. 

`AvailableSPIsReadBytes` stores the number of bytes received by the slave.

If slave received data, use the `SlaveRead()` method to obtain received data. User must provide the received length to this method. 

Note: If user does not read all of the available data in the device memory, remaining data is still available in the memory. 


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

 // Wait 5 seconds for slave operation. 
 // If operation times out, it means no data arrived to the SPI slave.
 if (task.Wait(5000))
 {
     // Slave received or transmitted data
     var receivedByteCount = availableAsyncData.AvailableSPIsReadBytes;

     // Check received data count
     if (receivedByteCount > 0)
     {
         byte[] slaveRxBytes = new byte[receivedByteCount];
         status = myDevice.SPI.SlaveRead(receivedByteCount, out slaveRxBytes, out var actualReadByteCount);
         Console.WriteLine($"Slave received {actualReadByteCount} bytes of data");
         foreach (var rxByte in slaveRxBytes)
         {
             Console.Write(Convert.ToString(rxByte, 16) + " ");
         }
     }
 }
 else
 {
     Console.WriteLine($"Timeout! ");
 }

 // Disable SPI slave
 myDevice.SPI.SlaveDisable();

 // Close device
 myDevice.Disconnect();
```
