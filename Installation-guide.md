## Installation guide for Ubuntu

### Installing Boost

Boost libraries must be installed. To install them, use the following commands in ubuntu terminal:

```Shell
sudo apt-get install libboost-all-dev
sudo apt-get install aptitude
aptitude search boost
```
<br/>

___
<br/>

## Adding the library to your project

  You must copy the **arduino_serial** folder (*or make a link [ubuntu] or shortcut [windows]*) into your project's folder and add/modify the next lines in your **CMakeLists.txt**:

```Cmake
# Replace <arduino_serial_path> with the actual folder path
add_subdirectory(<arduino_serial_path>)

include_directories(${RamRodArduinoSerial_INCLUDE_DIRS})
# or
target_include_directories(
  PRIVATE
    ${RamRodArduinoSerial_INCLUDE_DIRS}
)

# Replace <project_name> with the actual project name
target_link_libraries(<project_name>
  ${RamRodArduinoSerial_LIBRARIES}
)
...
```
<br/><br/>

