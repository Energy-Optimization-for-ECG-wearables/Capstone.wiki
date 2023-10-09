## Azure IoT Cloud Architecture
![image](https://github.com/shankar-shiv/FYP-Energy-Optimisation/assets/27565752/febd24c0-64a3-4eb3-b953-87d5dc4af480)

1. IoT systems can ingest device data through the Azure IoT device SDKs, Azure RTOS, Azure Sphere, or Azure IoT Edge.
2. IoT Hub, Azure IoT Hub Device Provisioning Service (DPS), or Azure Digital Twinse can provide device provisioning,
connectivity, and management.
3. For data storage and analytics:
• The hot path can be through Azure Stream Analyticse or Azure HDInsighte.
• The warm path can be through Azure Data Explorer e.
• The cold path can be through Azure SQL Databasee or Azure Cosmos DB &.
4. Management and business integration services can include Power Bl, Azure Maps, Search, API Management, Web
Apps, Mobile Apps, Dynamics 365, Flow, and Logic Apps.
For a detailed PaaS IoT reference architecture and discussion, see Azure IoT reference architecture.

## Connecting IoT Devices to Azure: IoT Hub and Event Hubs
Azure provides two key services, Azure IoT Hub and Azure Event Hubs, for handling data connectivity and communication in the cloud. While both can ingest large volumes of data with low latency and high reliability, they have distinct purposes.

1. Azure IoT Hub:
   - Purpose: Designed for connecting IoT devices to Azure cloud.
   - Features: Enables data gathering, business insights, and automation. Supports bi-directional communication for sending commands to devices and cloud intelligence to edge devices. Offers device-level identity for enhanced security.
   - Integration: Used for IoT data flow and works seamlessly with Azure IoT Edge.
   - Recommended for: IoT solutions and maximizing business value from IoT device connections.

2. Azure Event Hubs:
   - Purpose: Tailored for high-throughput data streaming scenarios, suitable for handling billions of requests daily.
   - Integration: Integrated into various Azure big data and analytics services such as Databricks, Stream Analytics, ADLS, and HDInsight.
   - Additional Features: Includes Event Hubs Capture and Auto-Inflate for scalability and big data application support.
   - Usage in IoT: IoT Hub utilizes Event Hubs for its telemetry data flow, leveraging Event Hubs' robust capabilities.

In summary, both Azure IoT Hub and Azure Event Hubs are designed for massive-scale data ingestion. However, IoT Hub is specialized for IoT-specific requirements and offers rich capabilities for maximizing the value of connecting IoT devices to Azure. Starting with IoT Hub for data ingestion ensures access to comprehensive IoT features as your business and technical needs evolve. For detailed comparisons between IoT Hub and Event Hubs, refer to the provided table for evaluating IoT capabilities. 

Reference: https://learn.microsoft.com/en-us/azure/iot-hub/iot-hub-compare-event-hubs

### IoT concepts and Azure IoT Hub (https://learn.microsoft.com/en-us/azure/iot-hub/iot-concepts-and-iot-hub)
Azure IoT Hub is a managed service hosted in the cloud that acts as a central message hub for communication between an IoT application and its attached devices. You can connect millions of devices and their backend solutions reliably and securely. Almost any device can be connected to an IoT hub. Several messaging patterns are supported, including device-to-cloud telemetry, uploading files from devices, and request-reply methods to control your devices from the cloud. IoT Hub also supports monitoring to help you track device creation, device connections, and device failures.

You can integrate IoT Hub with other Azure services to build complete, end-to-end solutions. For example, use:

* [Azure Event Grid](https://learn.microsoft.com/en-us/azure/event-grid/) to enable your business to react quickly to critical events in a reliable, scalable, and secure manner.

* [Azure Logic Apps](https://learn.microsoft.com/en-us/azure/logic-apps/) to automate business processes.

* [Azure Machine Learning](https://learn.microsoft.com/en-us/azure/machine-learning/) to add machine learning and AI models to your solution.

* [Azure Stream Analytics](https://learn.microsoft.com/en-us/azure/stream-analytics/) to run real-time analytic computations on the data streaming from your devices.

### Act on device data
IoT Hub gives you the ability to unlock the value of your device data with other Azure services so you can shift to predictive problem-solving rather than reactive management. Connect your IoT hub with other Azure services to do machine learning, analytics, and AI to act on real-time data, optimize processing, and gain deeper insights.

### Device identity and authentication
Every IoT hub has an identity registry that stores information about the devices and modules permitted to connect to it. Before a device or module can connect, there must be an entry for that device or module in the IoT hub's identity registry. A device or module authenticates with the IoT hub based on credentials stored in the identity registry.

We support two methods of authentication between the device and the IoT hub. You can use SAS token-based authentication or X.509 certificate authentication.

The SAS token method provides authentication for each call made by the device to IoT Hub by associating the symmetric key to each call. X.509 authentication allows authentication of an IoT device at the physical layer as part of the Transport Layer Security (TLS) standard connection establishment. The choice between the two methods is primarily dictated by how secure the device authentication needs to be, and availability of secure storage on the device (to store the private key securely).

You can set up and provision many devices at a time using the [IoT Hub Device Provisioning Service](https://learn.microsoft.com/en-us/azure/iot-dps/).

### What is an Azure Resource group?
An Azure resource group is a logical container into which Azure resources are deployed and managed. 

### What is an Azure IoT Hub?
An IoT hub acts as a central message hub for bi-directional communication between your IoT application and devices

### Deploying model

* https://www.kaggle.com/datasets/shayanfazeli/heartbeat
* https://www.kaggle.com/code/gregoiredc/arrhythmia-on-ecg-classification-using-cnn

## To try out an end-to-end IoT solution, check out the IoT Hub quickstarts:

* [Send telemetry from a device to IoT Hub](https://learn.microsoft.com/en-us/azure/iot-hub/quickstart-send-telemetry-cli)
* [Send telemetry from an IoT Plug and Play device to IoT Hub](https://learn.microsoft.com/en-us/azure/iot-develop/quickstart-send-telemetry-iot-hub?toc=/azure/iot-hub/toc.json&bc=/azure/iot-hub/breadcrumb/toc.json)
* [Quickstart: Control a device connected to an IoT hub](https://learn.microsoft.com/en-us/azure/iot-hub/quickstart-control-device)

## Tools
- [Azure IoT Explorer](https://github.com/Azure/azure-iot-explorer/releases): Cross-platform, GUI-based utility to monitor and manage Azure IoT. If you're using Raspberry Pi as your development platform, we recommend that you install IoT Explorer on another computer. If you don't want to install IoT Explorer, you can use Azure CLI to perform the same steps.