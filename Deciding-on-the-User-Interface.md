## Guiding questions
1. What are the options for creating a user interface?
There seems to be already a well documented Electron desktop application, see [this](https://nordicsemiconductor.github.io/pc-ble-driver-js/) and [this](https://github.com/NordicSemiconductor/pc-ble-driver-py) with lots of examples in which we can adapt for your use cases.

2. What factors should we consider?
We need more libraries support for the particular platform in which we are going to choose.

3. What is the platform we are aiming for (Desktop, Mobile application or Web)?

4. Is there software support for the respective platform, Android iOS Flutter React Native

| **Mobile application** | Description                                            | BLE library                                                                                   | Conclusion                                                                         |
| ---------------------- | ------------------------------------------------------ | --------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| Android                | Kotlin or Java (only Java is used for Azure functions) | Native BLE or [Kotlin-BLE-Library](https://github.com/NordicSemiconductor/Kotlin-BLE-Library) | While this is a good option, I don't have much confidence in using Android app dev |
| iOS                    | Uses Swift but incompatible with Azure                 | Native or [IOS-BLE-Library](https://github.com/NordicSemiconductor/IOS-BLE-Library)           | Rejected due to incompatibility with Azure Cloud side                              |
| Kivy (Python)          | Uses Python, compatible with Azure                     | [Android-BLE-Library](https://github.com/NordicSemiconductor/Android-BLE-Library)             | This seems like a plausible option but I do have to try out!                       |

| **Desktop application** | Description                        | BLE Library        |
| ----------------------- | ---------------------------------- | ------------------ |
| NiceGUI (Python)        | ⚠️ need to try                      | *need to research* |
| Reflex (Python)         | ⚠️ need to try                      | *need to research* |
| Dash (Python)           | ⚠️ need to try                      | *need to research* |
| Electron (Typescript)   | ⚠️ need to try                      | *need to research* |
| Kivy (Python)           | Uses Python, compatible with Azure |                    |

## Discussion on NiceGUI, Reflex
- https://www.reddit.com/r/Python/comments/16p4rgd/tkinter_gradio_and_dearpygui/
- https://www.reddit.com/r/Python/comments/16t8r3p/can_we_create_production_ready_applications_with/
- This link also explain the problems with streamlit's state management model. https://github.com/zauberzeug/nicegui/issues/1

### References
- [nRF Connect for Desktop](https://nordicsemiconductor.github.io/pc-nrfconnect-docs/)