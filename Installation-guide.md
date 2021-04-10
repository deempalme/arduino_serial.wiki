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
target_include_directories(${PROJECT_NAME}
  PRIVATE
    ${RamRodArduinoSerial_INCLUDE_DIRS}
)

# You could replace ${PROJECT_NAME} with the actual project name, if you do, make 
# sure it's changed in target_include_directories as well (if you are using it)
target_link_libraries(${PROJECT_NAME}
  ${RamRodArduinoSerial_LIBRARIES}
)
...
```
<br/><br/>

