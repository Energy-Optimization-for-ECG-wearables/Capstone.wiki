## Guiding questions
1. What are the options for creating a user interface?
There seems to be already a well documented Electron desktop application, see [this](https://nordicsemiconductor.github.io/pc-ble-driver-js/) and [this](https://github.com/NordicSemiconductor/pc-ble-driver-py) with lots of examples in which we can adapt for your use cases.

2. What factors should we consider?
We need more libraries support for the particular platform in which we are going to choose.

3. What is the platform we are aiming for (Desktop, Mobile application or Web)?

4. Is there software support for the respective platform, Android iOS Flutter React Native

| **Mobile application**    | pros                 | cons                                                   | BLE library                                                                                                                                                    | Github ⭐⬆️ |
| ------------------------- | -------------------- | ------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------- |
| Android                   | pros                 | Kotlin or Java (only Java is used for Azure functions) | Native BLE or [Kotlin-BLE-Library](https://github.com/NordicSemiconductor/Kotlin-BLE-Library)                                                                  | inf       |
| iOS                       | Uses Swift           | but incompatible with Azure                            | Native or [IOS-BLE-Library](https://github.com/NordicSemiconductor/IOS-BLE-Library)                                                                            | inf       |
| Kivy (Python)             | its all in python    | not really sure how it will turn out                   | [Android-BLE-Library](https://github.com/NordicSemiconductor/Android-BLE-Library)                                                                              |           |
| React Native (Typescript) | wide library support | not really confident                                   | [React Native BLE PLX](https://github.com/dotintent/react-native-ble-plx) and [react-native-ble-manager](https://github.com/innoveit/react-native-ble-manager) | 112k      |

| **Desktop application**                            | pros                       | cons                                                                                                  | BLE Library        | Github ⭐⬆️     |
| -------------------------------------------------- | -------------------------- | ----------------------------------------------------------------------------------------------------- | ------------------ | ------------- |
| [Textual](https://textual.textualize.io/) (Python) | its fast, runs in terminal | Does not have built-in support for images and does not really plot data (have to use another library) |                    | 21.6k         |
| NiceGUI (Python)                                   | NiceGUI (Python)           | ⚠️ need to try                                                                                         | _need to research_ | ⚠️ need to try |
| Reflex (Python)                                    | Reflex (Python)            | ⚠️ need to try                                                                                         | _need to research_ | ⚠️ need to try |
| Dash (Python)                                      | Dash (Python)              | ⚠️ need to try                                                                                         | _need to research_ | ⚠️ need to try |
| Electron (Typescript)                              | Electron (Typescript)      | ⚠️ need to try                                                                                         | _need to research_ | ⚠️ need to try |
| Kivy (Python)                                      | Kivy (Python)              | ⚠️ need to try                                                                                         |                    | ⚠️ need to try |
| customtkinter (Python)                             | customtkinter (Python)     | this library is under active development😱                                                             |                    | 8.6k          |

I will be testing Kivy, NiceGUI, Reflex, Dash, Electron and React Native.

## Discussion on NiceGUI, Reflex
- https://www.reddit.com/r/Python/comments/16p4rgd/tkinter_gradio_and_dearpygui/
- https://www.reddit.com/r/Python/comments/16t8r3p/can_we_create_production_ready_applications_with/
- This link also explain the problems with streamlit's state management model. https://github.com/zauberzeug/nicegui/issues/1

### References
- [nRF Connect for Desktop](https://nordicsemiconductor.github.io/pc-nrfconnect-docs/)