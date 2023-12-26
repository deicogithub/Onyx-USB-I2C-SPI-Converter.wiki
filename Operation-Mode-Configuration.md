Device pins are configured according to the operation mode of the device. Operation mode of the device can be set using the _SetOperationMode()_ method. See _OperationMode_ enumeration in the API reference.

```csharp
myDevice.SetOperationMode(OperationMode.I2C_SPI);
```

Above code sets the device operation mode to I2C_SPI mode. In this mode both I²C and SPI pins are configured and ready to be used.
