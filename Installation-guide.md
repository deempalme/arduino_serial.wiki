
## Installation guide for Windows

### Installing Boost

The installation of boost for windows is a little more complicated. You could download the source files or binaries from [boost official page](https://www.boost.org/doc/libs/1_75_0/more/getting_started/windows.html) and compile them or run the executable (from the binaries).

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

