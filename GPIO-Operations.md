# Output Configuration
GPIO pins’ directions can be configured using the `SetDirection()` method. Following example sets #5 and #7 pins as output. Output value of the pins configured as output can be set using the `SetOutput()` method. Following example sets the pin #7 to high.

```csharp
// Set Pin #5 and Pin #7 as output.
myDevice.GPIO.SetDirection((byte)(GPIO_Masks.GPIO_5_SPI_MISO | GPIO_Masks.GPIO_7_SPI_SCK));
// Set output value of Pin #7 to high
myDevice.GPIO.SetOutput((byte)(GPIO_Masks.GPIO_7_SPI_SCK));
```

Note: Any pin configured as an input is ignored by the SetOutput() method.

User can check values of all the GPIO pins by using the Read() method.

```csharp
//Get values
var status = myDevice.GPIO.Read(out var valueMask);

Console.WriteLine($"Output values are set to: {Convert.ToString(valueMask, 2).PadLeft(8,'0')}");
```

This method returns the GPIO values as a byte mask in the `valueMask` variable. Each bit in the first 6 bits in the mask represents the value of a GPIO pin. For example, above code returns 00001000 represented in binary. Fourth bit represents the Pin#7, which is set to high in the previous example.

# Input Configuration
GPIO pins can be configured as inputs using the `SetDirection()` method. Bit values must be set to zero in the byte mask to configure corresponding pin as input. Following example sets all the pins as input.

```csharp
// Set all pins as input.
myDevice.GPIO.SetDirection(0);
```

After configuring pins as input, user can set pull mode of each pin by using the `SetPull()` method. Pin #5 and #7’s pull modes can be set to pull-up using the following method. 

```csharp
// Set pull mode of the Pin#5 and Pin#7 to pull-up
myDevice.GPIO.SetPull((byte)(GPIO_Masks.GPIO_5_SPI_MISO | GPIO_Masks.GPIO_7_SPI_SCK));
```

To read the value of the pins Read() method can be used. 

```csharp
//Get values
var status = myDevice.GPIO.Read(out var valueMask);
```

For example, pin #9 is connected to high value, where pins #5 and #7 are not connected. Read value mask is 00101100 which is exactly the expected result. Pin #9 is high, and pins #5 and #7 is also high due to the pull-ups.

