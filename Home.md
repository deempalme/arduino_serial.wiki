<img src="images/intro.gif" alt="Animated intro">

## Introduction

**Arduino serial** is a multi-platform library to communicate to arduino devices throught the serial port

 graphical visualizer based on OpenGL, GLSL and GLFW. It was developed performance-wise and it should achieve maximum performance peak if a multi-core processor and Graphics Card are available in your system. This current version only supports configuration through code.

You should read the <a href="Installation guide">installation guide</a> to setup all the necessary libraries and get your Visualizer ready to run.

This is the guide for the library:

| Functions | Description |
|---        | ---         |
| [(constructor)](Constructor) | Creates the serial port object. |
| [if(serial)](Serial) | Indicates if the specified Serial port is ready. |
| [available()](Available) | Get the number of bytes (characters) available for reading. |
| [available_for_write()](Availabel-for-write) | Get the number of bytes (characters) available for writing in the serial buffer without blocking the write operation. |
| [begin()](Begin) | Opening serial communication. |
| [end()](End) | Disables serial communication. |
| [find()](Find) | Reads data from the serial buffer until the target is found. |
| [find_until(Find-until)](Find-until) | Reads data from the serial buffer until the target is found. |
| [flush()](Flush) | Waits for the transmission of outgoing serial data to complete. |
| [parse_float()](Parse-float) |  |
| [parse_int()](Parse-int) |  |
| [peek()](Peek) | Peeking the next character in the reading buffer |
| [print()](Print) |  |
| [print_ln()](Print-line) |  |
| [read()](Read) | Reads incoming serial data. |
| [read_bytes()](Read-bytes) | Read a certain quantity of bytes |
| [read_bytes_until()](Read-bytes-until) | Read a certain quantity of bytes or until certain character is reached |
| [read_string()](Read-string) | Reading a string |
| [read_string_until()](Read-string-until) | Reading a string up to a termination character |
| [set_timeout()](Set-timeout) | Sets the maximum milliseconds to wait for serial data. It defaults to 1000 milliseconds. |
| [write()](Write) | Writing a single byte |
| [serial_event()](Serial-event) | Writing a string |
