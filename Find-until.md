## find_until()

### Description

Reads data from the serial buffer until a target string of given length or terminator string is found.

### Sintax

```c++
bool find_until(const char target, const char terminal);
```

### Parameters

| Data type | Variable | Description |
| --- | --- | --- |
| `const char` | target | The string to search for. |
| `const char` | terminal | The terminal string in the search. |

### Returns

| Data type | Description |
| --- | --- |
| `bool` | Returns `true` if the target string is found, `false` if it times out. |

### Example code

```c++
#include <iostream>
#include "ramrod/arduino/serial.h"

int main(int argc, char *argv[]){
  // Opening a serial port /dev/ttyACM0 with a baut rate of 9600 and with
  // default configuration: 8 bit character size, no parity, and 1 stop bit
  ramrod::arduino::serial Serial("/dev/ttyACM0", 9600, SERIAL_8N1);

  // Looking for the first "space" character until a new-line character
  // '\n' is found
  if(Serial.find_until(' ', '\n')){
    std::cout << "Character was found!!" << std::endl;
  }else{
    std::cout << "Character NOT found!!" << std::endl;
  }

  return 0;
}
```

