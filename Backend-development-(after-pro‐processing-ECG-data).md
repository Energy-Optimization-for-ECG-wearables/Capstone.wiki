## Architecture
![image](https://github.com/shankar-shiv/FYP-Energy-Optimisation/assets/27565752/b5a0675b-94a2-4eec-af18-718eecf45c6e)

Where the 'Application chip' is just generic hardware (i.e. a Windows, Linux or macOS device), although it could also be an Arduino or Raspberry Pi for example.


# Programming language bindings
- [pc-ble-driver-py Python bindings](https://github.com/NordicSemiconductor/pc-ble-driver-py) 
is a serialization library over serial port that provides Python bindings for the [nrf ble driver library](https://github.com/NordicSemiconductor/pc-ble-driver). The Python bindings require that the development kit you use is programmed with the correct connectivity firmware. [Hardware setup](https://github.com/NordicSemiconductor/pc-ble-driver/tree/master#hardware-setup)

- [pc-ble-driver-js Node.JS bindings](https://github.com/NordicSemiconductor/pc-ble-driver-js)

- [Kotlin-BLE-Library](https://github.com/NordicSemiconductor/Kotlin-BLE-Library) The library simplifies usage of Android Bluetooth Low Energy on Android. It is a wrapper around native API and uses Kotlin Coroutines for asynchronous operations. The usage is designed to be more natural according to the BLE specification.

## Reference links
- [Desktop library for Bluetooth low energy development](https://github.com/NordicSemiconductor/pc-ble-driver/tree/master#hardware-setup)
- [Nordic Semiconductor Github](https://github.com/NordicSemiconductor)

### Examples
- https://github.com/NordicSemiconductor/pc-ble-driver/blob/master/examples/heart_rate_collector/main.c
- https://github.com/NordicSemiconductor/pc-ble-driver/blob/master/examples/heart_rate_monitor
- https://github.com/NordicSemiconductor/pc-ble-driver/blob/master/examples/README.md