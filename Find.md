## find()

### Description

Reads data from the serial buffer until the target is found.

### Sintax

```c++
// Overload #1
bool find(const char target);
// Overload #2
bool find(const char target, const std::size_t length);
```

### Parameters

| Data type | Variable | Description |
| --- | --- | --- |
| `const char` | target | The string to search for. |
| `const std::size_t` | length | Length of the target. |

### Returns

| Data type | Description |
| --- | --- |
| `bool` | Returns `true` if target is found, `false` if it times out. |

### Example code

```c++
#include <iostream>
#include "ramrod/arduino/serial.h"

int main(int argc, char *argv[]){
  // Opening a serial port /dev/ttyACM0 with a baut rate of 9600 and with
  // default configuration: 8 bit character size, no parity, and 1 stop bit
  ramrod::arduino::serial Serial("/dev/ttyACM0", 9600, SERIAL_8N1);

  // Looking for the first "space" character during the next 32 characters
  // stored in the read serial buffer
  if(Serial.find(" ", 32)){
    std::cout << "Character was found!!" << std::endl;
  }else{
    std::cout << "Character NOT found!!" << std::endl;
  }

  return 0;
}
```

