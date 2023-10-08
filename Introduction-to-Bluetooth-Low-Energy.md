## Introduction to Bluetooth Low Energy

## To Zephyr or not to Zephyr? BLE development on nrf52? 
- This reddit comment makes it explicit that nRF53 uses Zephyr, https://www.reddit.com/r/embedded/comments/q1vjz5/to_zephyr_or_not_to_zephyr_ble_development_on/
> I think it depends also on your long term goals. Like you mentioned, all future advancements for Nordic are going to be in Zephyr-land. If you ever want to use the nRF53 or nRF9160, you'll need to use Zephyr. As others have mentioned, I think Zephyr is a little more complicated to get up and running, and to wrap your head around the architecture, device tree, Kconfig, west, etc. But once you have it running, I find it much easier to use BLE with the Zephyr BLE stack vs the Nordic SoftDevices. If you plan to stick with this chipset or similar moving into the future, I think it's worth the effort to learn Zephyr now. If this is a one-off and you just need to quickly do something now, you can stick with the NRF SDK. 

> One other thing to note is that the nRF Connect SDK (Zephyr for Nordic) does not always implement all the chip features the same way as they do with the older SDK. For example, if you want the lowest power consumption for monitoring a GPIO, you'll need to use the older NRFX GPIOTE driver instead of Zephyr, because the implementation in Zephyr is incomplete and consumes more power.

## What to Consider when Integrating BLE in your React Native App
* https://stormotion.io/blog/what-to-consider-when-integrating-ble-in-your-react-native-app/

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