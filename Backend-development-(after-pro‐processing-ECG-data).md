## Architecture
![image](https://github.com/shankar-shiv/FYP-Energy-Optimisation/assets/27565752/b5a0675b-94a2-4eec-af18-718eecf45c6e)

Where the 'Application chip' is just generic hardware (i.e. a Windows, Linux or macOS device), although it could also be an Arduino or Raspberry Pi for example.

## [Getting started](https://github.com/NordicSemiconductor/pc-ble-driver-js#getting-started)
- The [examples](https://github.com/NordicSemiconductor/pc-ble-driver-js/blob/master/examples) and [integration tests](https://github.com/NordicSemiconductor/pc-ble-driver-js/blob/master/test) may be used as a starting point for development with pc-ble-driver-js. Examples include a [heart rate monitor](https://github.com/NordicSemiconductor/pc-ble-driver-js/blob/master/examples/heart_rate_monitor.js) (BLE peripheral) and [heart rate collector](https://github.com/NordicSemiconductor/pc-ble-driver-js/blob/master/examples/heart_rate_collector.js) (BLE master) and show the basic structure of an application built on pc-ble-driver-js. To run the heart rate monitor example, verify your nRF5 connectivity chip is set-up and connected to your PC and run:

$ node examples/heart_rate_monitor.js <PORT> <SD_API_VERSION>
To get more information about the command options you can run the command without any arguments.

# Programming language bindings
- [pc-ble-driver-py Python bindings](https://github.com/NordicSemiconductor/pc-ble-driver-py) 
is a serialization library over serial port that provides Python bindings for the [nrf ble driver library](https://github.com/NordicSemiconductor/pc-ble-driver). The Python bindings require that the development kit you use is programmed with the correct connectivity firmware. [Hardware setup](https://github.com/NordicSemiconductor/pc-ble-driver/tree/master#hardware-setup)

- [pc-ble-driver-js Node.JS bindings](https://github.com/NordicSemiconductor/pc-ble-driver-js) The pc-ble-driver-js library allows an nRF5 connectivity chip running Nordic Semiconductor's SoftDevice to be controlled by a Node.js application. The communication with the connectivity chip happens over serial port using [BLE Serialization](https://infocenter.nordicsemi.com/index.jsp?topic=%2Fcom.nordic.infocenter.sdk5.v12.0.0%2Flib_serialization.html). The pc-ble-driver-js library is higher-level than pc-ble-driver and leans towards 'convention over configuration'. This module may be useful for tasks ranging from automated BLE testing to [desktop applications](https://www.nordicsemi.com/eng/Products/Bluetooth-low-energy/nRF-Connect-for-desktop) and BLE gateways.

- [Kotlin-BLE-Library](https://github.com/NordicSemiconductor/Kotlin-BLE-Library) The library simplifies usage of Android Bluetooth Low Energy on Android. It is a wrapper around native API and uses Kotlin Coroutines for asynchronous operations. The usage is designed to be more natural according to the BLE specification.

## Reference links
- [Desktop library for Bluetooth low energy development](https://github.com/NordicSemiconductor/pc-ble-driver/tree/master#hardware-setup)
- [Nordic Semiconductor Github](https://github.com/NordicSemiconductor)

### Examples
- https://github.com/NordicSemiconductor/pc-ble-driver/blob/master/examples/heart_rate_collector/main.c
- https://github.com/NordicSemiconductor/pc-ble-driver/blob/master/examples/heart_rate_monitor
- https://github.com/NordicSemiconductor/pc-ble-driver/blob/master/examples/README.md