## What are we supposed to predict from ECG data?
### The ECG Trace (https://www.ncbi.nlm.nih.gov/books/NBK2214/ and https://www.ncbi.nlm.nih.gov/books/NBK536878/)

An ECG is used to see how the heart is functioning. It mainly records how often the heart beats (heart rate) and how regularly it beats (heart rhythm). It can give us important information, for instance about possible narrowing of the coronary arteries, a heart attack or an irregular heartbeat like [atrial fibrillation](https://www.ncbi.nlm.nih.gov/books/n/pmh_iqwig/glossary/def-item/def574/).

Atrial fibrillation is a type of arrhythmia where the heart’s atria (the chambers where blood enters the heart) beat very rapidly and irregularly. This is not usually acutely life-threatening, but with time it can increase the risk of having a stroke. This is due to small blood clots that are then more likely to occur in the atria because the normal flow of blood is affected.

### What does an ECG show? https://www.ncbi.nlm.nih.gov/books/NBK536878/
If the heart is beating steadily, it will produce the typical ECG pattern: The first peak (P wave) shows how the electrical impulse (excitation) spreads across the two atria of the heart. The atria contract (squeeze), pumping blood into the ventricles, and then immediately relax. The electrical impulse then reaches the ventricles. This can be seen in the Q, R and S waves of the ECG, which is called the QRS complex. The ventricles contract. Then the T wave shows that the electrical impulse has stopped spreading, and the ventricles relax once again.

**Heart diseases and irregular heartbeats can be detected in ECGs. What they look like and how they develop can help us find out what the underlying causes are.**

![image](https://github.com/shankar-shiv/FYP-Energy-Optimisation/assets/27565752/1b13d74b-779f-4800-9c23-519ca5272f65)


The ECG machine processes the signals picked up from the skin by electrodes and produces a graphic representation of the electrical activity of the patient's heart. The basic pattern of the ECG is logical:
* electrical activity towards a lead causes an upward deflection
* electrical activity away from a lead causes a downward deflection
* depolarization and repolarization deflections occur in opposite directions
The basic pattern of this electrical activity was first discovered over a hundred years ago. It comprises three waves, which have been named P, QRS (a wave complex), and T.

![image](https://github.com/shankar-shiv/FYP-Energy-Optimisation/assets/27565752/f2ec354f-7e91-477f-bc4f-42c3f52008b2)

The basic pattern of electrical activity across the heart.

**P wave**:
The P wave is a small deflection wave that represents atrial depolarization.

**PR interval**:
The PR interval is the time between the first deflection of the P wave and the first deflection of the QRS complex.

**QRS wave complex**:
The three waves of the QRS complex represent ventricular depolarization. For the inexperienced, one of the most confusing aspects of ECG reading is the labeling of these waves. The rule is: if the wave immediately after the P wave is an upward deflection, it is an R wave; if it is a downward deflection, it is a Q wave: small Q waves correspond to depolarization of the interventricular septum. Q waves can also relate to breathing and are generally small and thin. They can also signal an old myocardial infarction (in which case they are big and wide)
the R wave reflects depolarization of the main mass of the ventricles –hence it is the largest wave
the S wave signifies the final depolarization of the ventricles, at the base of the heart
ST segment
The ST segment, which is also known as the ST interval, is the time between the end of the QRS complex and the start of the T wave. It reflects the period of zero potential between ventricular depolarization and repolarization.

**T wave**:
T waves represent ventricular repolarization (atrial repolarization is obscured by the large QRS complex).

#### ECG Abnormalities

**Normal variations**

* Small Q waves and inverted T waves in lead III often disappear on deep inspiration. Occasional septal Q waves can be seen in other leads.
* ST elevation following an S wave ("high take off") is common in leads V2–V4 and is quite normal. Differentiating this from pathological ST elevation can be difficult and relies on the patient's history and the availability of a previous ECG. These "repolarization abnormalities" are more common in the young and in athletes.
* T-wave inversion is common in Afro-Caribbean blacks.
* U waves – small extra waves following T waves – are seen in hypokalemic patients, but can also represent a normal variant.
* Ventricular extrasystoles – no P waves, broad and abnormal QRS complexes, and T waves interspersed between normal sinus rhythm – sometimes occur and do not require further investigation unless they are associated with symptoms (such as dizziness, palpitations, exercise intolerance, chest pain, shortness of breath) or occur several times every minute.

**Pathological variations Long PR interval**

A distance of more than five small squares from the start of the P wave to the start of the R wave (or Q wave if there is one) constitutes first-degree heart block (see [Figure 10](https://www.ncbi.nlm.nih.gov/books/NBK2214/figure/A109/?report=objectonly)). It rarely requires action, but in the presence of other abnormalities might be a sign of hyperkalemia, digoxin toxicity, or cardiomyopathy.

**Q waves**
A normal ECG has only very small Q waves. A downward deflection immediately following a P wave that is wider than two small squares or greater in height than a third of the subsequent R wave is significant: such Q waves can represent previous infarction (see [Figure 11](https://www.ncbi.nlm.nih.gov/books/NBK2214/figure/A112/?report=objectonly), previous page).

## Sample Architecture
![image](https://github.com/shankar-shiv/FYP-Energy-Optimisation/assets/27565752/6ae5ccec-f953-4d72-9658-841fdbd3a4b3)

Where the 'Edge Device' is just generic hardware (i.e. a Windows, Linux or macOS device), although it could also be an Arduino or Raspberry Pi for example.

![image](https://github.com/shankar-shiv/FYP-Energy-Optimisation/assets/27565752/a1b32b3c-a554-4de1-bae3-c9441049c733)


## NodeJS
- All functionality of pc-ble-driver-js is exposed through its [api](https://github.com/NordicSemiconductor/pc-ble-driver-js/blob/master/api). Other directories in pc-ble-driver-js/ are for building, binding to C/C++, and testing, and a developer building an application on top of pc-ble-driver-js need not concern themselves with these details.

- [Adapter](https://github.com/NordicSemiconductor/pc-ble-driver-js/blob/master/api/adapter.js) is the core component of pc-ble-driver-js's api. An Adapter sends serialized commands to the nRF5 connectivity chip, which in-turn executes the corresponding SoftDevice functionality. Any events the nRF5 connectivity chip receives from the SoftDevice are serialized and forwarded to the Adapter, which parses and handles these events.

An `Adapter`:

* Sends commands to the nRF5 connectivity chip
* Parses and handles events from the nRF5 connectivity chip
* Stores and organizes BLE related state
* Logs info with the specified verbosity

An Adapter does all this with a 'convention over configuration' approach, and this leads to a high-level api exposed to the developer. SoftDevice functionality is exposed by Adapter through a set of methods that often have default or optional parameters. Events are parsed and errors are checked for/handled by Adapter before being emitted for the application's use. BLE related state is maintained by Adapter and provided to the application through a simplified interface. This makes life easy for the developer, but in the (hopefully rare) case where finer control of the SoftDevice is required, this approach may be limiting. In this case the developer may need to create an issue, modify or extend api/, or if it makes sense, move to using [pc-ble-driver](https://github.com/NordicSemiconductor/pc-ble-driver) directly in a C/C++ environment.

Follow the [examples](https://github.com/NordicSemiconductor/pc-ble-driver-js/blob/master/examples) and [integration tests](https://github.com/NordicSemiconductor/pc-ble-driver-js/blob/master/test) for high-level best-practice use of pc-ble-driver-js.

## [Getting started](https://github.com/NordicSemiconductor/pc-ble-driver-js#getting-started)
- The [examples](https://github.com/NordicSemiconductor/pc-ble-driver-js/blob/master/examples) and [integration tests](https://github.com/NordicSemiconductor/pc-ble-driver-js/blob/master/test) may be used as a starting point for development with pc-ble-driver-js. Examples include a [heart rate monitor](https://github.com/NordicSemiconductor/pc-ble-driver-js/blob/master/examples/heart_rate_monitor.js) (BLE peripheral) and [heart rate collector](https://github.com/NordicSemiconductor/pc-ble-driver-js/blob/master/examples/heart_rate_collector.js) (BLE master) and show the basic structure of an application built on pc-ble-driver-js. To run the heart rate monitor example, verify your nRF5 connectivity chip is set-up and connected to your PC and run:

`$ node examples/heart_rate_monitor.js <PORT> <SD_API_VERSION>`

To get more information about the command options you can run the command without any arguments.

# Programming language bindings
- [pc-ble-driver-py Python bindings](https://github.com/NordicSemiconductor/pc-ble-driver-py) 
is a serialization library over serial port that provides Python bindings for the [nrf ble driver library](https://github.com/NordicSemiconductor/pc-ble-driver). The Python bindings require that the development kit you use is programmed with the correct connectivity firmware. [Hardware setup](https://github.com/NordicSemiconductor/pc-ble-driver/tree/master#hardware-setup)

- [pc-ble-driver-js Node.JS bindings](https://github.com/NordicSemiconductor/pc-ble-driver-js) The pc-ble-driver-js library allows an nRF5 connectivity chip running Nordic Semiconductor's SoftDevice to be controlled by a Node.js application. The communication with the connectivity chip happens over serial port using [BLE Serialization](https://infocenter.nordicsemi.com/index.jsp?topic=%2Fcom.nordic.infocenter.sdk5.v12.0.0%2Flib_serialization.html). The pc-ble-driver-js library is higher-level than pc-ble-driver and leans towards 'convention over configuration'. This module may be useful for tasks ranging from automated BLE testing to [desktop applications](https://www.nordicsemi.com/eng/Products/Bluetooth-low-energy/nRF-Connect-for-desktop) and BLE gateways.

- [Kotlin-BLE-Library](https://github.com/NordicSemiconductor/Kotlin-BLE-Library) The library simplifies usage of Android Bluetooth Low Energy on Android. It is a wrapper around native API and uses Kotlin Coroutines for asynchronous operations. The usage is designed to be more natural according to the BLE specification.

## Reference links
- [Desktop library for Bluetooth low energy development](https://github.com/NordicSemiconductor/pc-ble-driver/tree/master#hardware-setup)
- [Nordic Semiconductor Github](https://github.com/NordicSemiconductor)
- https://infocenter.nordicsemi.com/index.jsp?topic=%2Fstruct_nrftools%2Fstruct%2Fnrftools_nrfconnect.html

### [API Docs](https://github.com/NordicSemiconductor/pc-ble-driver-js#api-docs)
- https://nordicsemiconductor.github.io/pc-ble-driver-js/

Note: The development environment will be using WSL.

### Examples
- https://github.com/NordicSemiconductor/pc-ble-driver/blob/master/examples/heart_rate_collector/main.c
- https://github.com/NordicSemiconductor/pc-ble-driver/blob/master/examples/heart_rate_monitor
- https://github.com/NordicSemiconductor/pc-ble-driver/blob/master/examples/README.md