# Transmit and Receive Buffer Limits
Due to the Onyx's memory limits, any data larger than 2KB is divided into chunks of 2KB data and operation is performed chunk by chunk.

# Operation' Durations
A handshake mechanism is present in the communication between Onyx and PC. Thus, making sequential operations slower. Each operation is performed in 150-200 milliseconds.

# Asynchronous Slave Operation
Asynchronous slave receive buffer sizes are 2KB for both I²C and SPI. Any data received by the slave device is written into buffer circularly. Slave read operations clear the receive buffers. If user does not read the available data and received data exceeds the buffer size, old data is overridden.

