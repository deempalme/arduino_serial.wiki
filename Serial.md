## if(Serial)

### Description

Indicates if the specified _Serial port_ is **ready**.

### Sintax

```c++
if(Serial){
  // This will be executed if the serial port is open
}
```

### Parameters

`none`

### Returns

| Data type | Description |
| --- | --- |
| `bool` | Returns `true` if the specified serial port is available. |

### Example code

```c++
#include <iostream>
#include "ramrod/arduino/serial.h"

int main(int argc, char *argv[]){
  // Opening the serial port /dev/ttyACM0 with a baut rate of 9600 and with
  // default configuration: 8 bit character size, no parity, and 1 stop bit
  ramrod::arduino::serial Serial("/dev/ttyACM0", 9600, SERIAL_8N1);

  // Checking if the serial port is open
  if(Serial){
    // This will be executed if the serial port is open
    std::cout << "The port is open!!!" << std::endl;
  }

  return 0;
}
```

### See also

[[(constructor)|Constructor]], [[begin()|Begin]]