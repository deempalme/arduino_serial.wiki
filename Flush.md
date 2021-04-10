## flush()

### Description

Waits for the transmission of outgoing serial data to complete.

### Sintax

```c++
void flush();
```

### Parameters

`none`

### Returns

`void`

### Example code

```c++
#include "ramrod/arduino/serial.h"

int main(int argc, char *argv[]){
  // Opening the serial port /dev/ttyACM0 with a baut rate of 9600 and with
  // default configuration: 8 bit character size, no parity, and 1 stop bit
  ramrod::arduino::serial Serial("/dev/ttyACM0", 9600, SERIAL_8N1);

  // Sending a string throught the serial port
  Serial.write("Using the serial port in arduino is easy!!!");

  // Waiting for write to finish
  Serial.flush();

  return 0;
}
```

### See more

[[(constructor)|Constructor]], [[write()|Write]]