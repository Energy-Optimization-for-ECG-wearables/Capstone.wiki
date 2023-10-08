## Introduction to Bluetooth Low Energy

## Difference between nRF5 SDK vs nRF5 Connect SDK
* nRF5 SDK: It is worth noting that the nRF5 SDK is natively a “bare-metal” SDK which does not depend on an RTOS, however, the SDK also provides porting examples for some real-time operating system (RTOS) variants like FreeRTOS. The Bluetooth LE stack used by the nRF5 SDK is called SoftDevice. It is a full stack including both host and controller layers in one binary file. There are several variants of SoftDevices containing different feature sets. SoftDevices are regarded as the most stable and the most popular Bluetooth LE stacks in the market as they provide cutting-edge performance and outstanding interoperability. _Maintenance mode_

* nRF5 Connect SDK: nRF Connect SDK is distributed with a scalable RTOS and supports the nRF91, nRF53, and nRF52 Series. It integrates the Zephyr Real-Time Operating System (RTOS) and a wide range of applications, samples, application and networking protocols, libraries, the MCUBoot – bootloader, hardware drivers, and more. _Active mode_

<html>
<body>
<!--StartFragment-->

| Feature                               | nRF5 SDK         | nRF Connect SDK                                                      |
| ------------------------------------- | ---------------- | -------------------------------------------------------------------- |
| First release date                    | 2012             | 2018                                                                 |
| State                                 | Maintenance only | Active                                                               |
| Official documentation                | Link             | Link                                                                 |
| Latest Bluetooth LE version supported | 5                | Latest                                                               |
| Zigbee support                        | Separate SDK     | Yes                                                                  |
| Thread support                        | Separate SDK     | Yes                                                                  |
| Bluetooth mesh support                | Separate SDK     | Yes                                                                  |
| HomeKit integration                   | Separate SDK     | Yes                                                                  |
| Matter support                        | No               | Yes                                                                  |
| Find My Network integration           | No               | Yes                                                                  |
| ANT support                           | Yes              | Yes (on the nRF5340)                                                 |
| 2.4 GHz proprietary support           | Yes              | Yes                                                                  |
| LTE-M/NB-IoT support                  | No               | Yes                                                                  |
| Native RTOS support                   | No               | Yes                                                                  |
| nRF91 Series support                  | No               | Yes                                                                  |
| nRF53 Series support                  | No               | Yes                                                                  |
| nRF52 Series support                  | Yes              | Yes                                                                  |
| nRF51 Series support                  | Yes*             | Partial                                                              |
| Bluetooth LE stack options            | SoftDevice       | SoftDevice controller + Zephyr hostORZephyr controller + Zephyr host |
| --                                    | --               | --                                                                   |
| Distribution model                    | Zip file         | GitHub                                                               |
| Native version control/collaboration  | No               | Yes                                                                  |

<!--EndFragment-->
</body>
</html>

### Power Consumption between nRF5 SDK vs nRF Connect SDK
* nRF5 SDK power draw is 189.57 uA and nRF5 Connect SDK power draw is 186uA after adding CONFIG_SERIAL=n to the prj.conf file  
- https://devzone.nordicsemi.com/f/nordic-q-a/94293/high-current-draw-beacon-example---nrf52840---on-nrf-connect-sdk-vs-nrf5-sdk
- https://devzone.nordicsemi.com/nordic/nordic-blog/b/blog/posts/nrf-connect-sdk-and-nrf5-sdk-statement

## Examples of using BLE on nRF5
- https://www.ubiqueiot.com/posts/zephyr-ble

## nRF5 VSCode
- https://devzone.nordicsemi.com/nordic/nordic-blog/b/blog/posts/nrf-connect-for-visual-studio-code-preview

## nRF Connect mobile app (automation)
- https://github.com/NordicSemiconductor/Android-nRF-Connect/blob/main/documentation/Macros/README.md

## FAQ
1. Why did you choose Zephyr instead of Free RTOS? Nordic Semiconductor chose to base its SDK on the Zephyr RTOS due to its rich ecosystem, high configurability, and modularity. These offer developers the flexibility to build size-optimized software for memory-constrained devices as well as powerful and complex software for more advanced devices and applications.

When comparing Zephyr with other RTOSs, Zephyr is  “batteries included”. It’s a full-blown RTOS (more than just a kernel) with all the pieces needed to build an embedded application for the present and the future. This includes features like middleware, file systems, Crypto and security libraries, device management with FW update support, Internet protocol stacks, and wireless communication stacks. Having all pieces delivered through one platform reduces development time as all pieces are tested together.

## References
- https://learn.adafruit.com/introduction-to-bluetooth-low-energy/gatt