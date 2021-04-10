## (constructor)

### Description

Creates the serial port object.

And optionally opens a port and sets the data rate in bits per second (_baud_) for serial data transmission. For communicating with Serial Monitor, make sure to use one of the baud rates listed in the menu at the bottom right corner of the _Arduino IDE_ screen. You can, however, specify other rates - for example, to communicate over pins 0 and 1 with a component that requires a particular baud rate.

An optional second argument configures the data, parity, and stop bits. The default is 8 data bits, no parity, one stop bit.


### Sintax

```c++
// Overload #1
ramrod::arduino::serial();
// Overload #2
ramrod::arduino::serial(const std::string &port_name,
                        const unsigned int rate,
                        const int config = SERIAL_8N1);
```

### Parameters

<table>
  <tbody>
    <tr>
      <th>Data type</th>
      <th>Variable</th>
      <th>Description</th>
    </tr>
    <tr>
      <td><code>const std::string&</code></td>
      <td>port_name</td>
      <td>Defines the port name where arduino is connected.</td>
    </tr>
    <tr>
      <td><code>const unsigned int</code></td>
      <td>rate</td>
      <td>In bits per second (baud).</td>
    </tr>
    <tr>
      <td><code>const int</code></td>
      <td>config</td>
      <td>Sets data, parity, and stop bits. Valid values are:<br>
        <code>SERIAL_5N1<br>
          SERIAL_6N1<br>
          SERIAL_7N1<br>
          SERIAL_8N1 (the default)<br>
          SERIAL_5N2<br>
          SERIAL_6N2<br>
          SERIAL_7N2<br>
          SERIAL_8N2<br>
          SERIAL_5E1: even parity<br>
          SERIAL_6E1<br>
          SERIAL_7E1<br>
          SERIAL_8E1<br>
          SERIAL_5E2<br>
          SERIAL_6E2<br>
          SERIAL_7E2<br>
          SERIAL_8E2<br>
          SERIAL_5O1: odd parity<br>
          SERIAL_6O1<br>
          SERIAL_7O1<br>
          SERIAL_8O1<br>
          SERIAL_5O2<br>
          SERIAL_6O2<br>
          SERIAL_7O2<br>
          SERIAL_8O2</code>
        </td>
    </tr>
  </tbody>
</table>



### Returns

`void`

### Example code

```c++
#include "ramrod/arduino/serial.h"

int main(int argc, char *argv[]){
  // Opening a serial port /dev/ttyACM0 with a baut rate of 9600 and with
  // default configuration: 8 bit character size, no parity, and 1 stop bit
  ramrod::arduino::serial Serial("/dev/ttyACM0", 9600, SERIAL_8N1);

  // Only creating a serial port object (there is no port opening)
  ramrod::arduino::serial Serial_2();

  // Opening the second serial port /dev/ttyACM1 with a baut rate of 9600 
  // and with default configuration: 8 bit character size, no parity, 
  // and 1 stop bit
  Serial.begin("/dev/ttyACM1", 9600, SERIAL_8N1);

  return 0;
}
```

### Notes and warnings

For USB CDC serial ports (e.g. `Serial` on the Leonardo), `overloaded (constructor) #2` is irrelevant. You can use any baud rate and configuration for serial communication with these ports. See the list of available serial ports for each board on the [Serial main page](https://www.arduino.cc/reference/en/language/functions/communication/serial/).

The only `config` value supported for the _second serial port_ on the **Arduino Nano 33 BLE** and **Nano 33 BLE Sense** boards is `SERIAL_8N1`.
