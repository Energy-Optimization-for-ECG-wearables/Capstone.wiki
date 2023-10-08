## Introduction to Bluetooth Low Energy

## Difference between nRF5 SDK vs nRF5 Connect SDK
* nRF5 SDK: It is worth noting that the nRF5 SDK is natively a “bare-metal” SDK which does not depend on an RTOS, however, the SDK also provides porting examples for some real-time operating system (RTOS) variants like FreeRTOS. The Bluetooth LE stack used by the nRF5 SDK is called SoftDevice. It is a full stack including both host and controller layers in one binary file. There are several variants of SoftDevices containing different feature sets. SoftDevices are regarded as the most stable and the most popular Bluetooth LE stacks in the market as they provide cutting-edge performance and outstanding interoperability. _Maintenance mode_

* nRF5 Connect SDK: nRF Connect SDK is distributed with a scalable RTOS and supports the nRF91, nRF53, and nRF52 Series. It integrates the Zephyr Real-Time Operating System (RTOS) and a wide range of applications, samples, application and networking protocols, libraries, the MCUBoot – bootloader, hardware drivers, and more. _Active mode_

- https://devzone.nordicsemi.com/nordic/nordic-blog/b/blog/posts/nrf-connect-sdk-and-nrf5-sdk-statement


## nRF Connect mobile app (automation)
- https://github.com/NordicSemiconductor/Android-nRF-Connect/blob/main/documentation/Macros/README.md

### References
- https://learn.adafruit.com/introduction-to-bluetooth-low-energy/gatt