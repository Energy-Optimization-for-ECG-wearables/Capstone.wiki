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

### Connecting IoT Devices to Azure: IoT Hub and Event Hubs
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

In summary, both Azure IoT Hub and Azure Event Hubs are designed for massive-scale data ingestion. However, IoT Hub is specialized for IoT-specific requirements and offers rich capabilities for maximizing the value of connecting IoT devices to Azure. Starting with IoT Hub for data ingestion ensures access to comprehensive IoT features as your business and technical needs evolve. For detailed comparisons between IoT Hub and Event Hubs, refer to the provided table for evaluating IoT capabilities. https://learn.microsoft.com/en-us/azure/iot-hub/iot-hub-compare-event-hubs

### IoT concepts and Azure IoT Hub


#### What is an Azure Resource group?
An Azure resource group is a logical container into which Azure resources are deployed and managed. 

#### What is an Azure IoT Hub?
An IoT hub acts as a central message hub for bi-directional communication between your IoT application and devices

### Deploying model

* https://www.kaggle.com/datasets/shayanfazeli/heartbeat
* https://www.kaggle.com/code/gregoiredc/arrhythmia-on-ecg-classification-using-cnn

## Tools
- [Azure IoT Explorer](https://github.com/Azure/azure-iot-explorer/releases): Cross-platform, GUI-based utility to monitor and manage Azure IoT. If you're using Raspberry Pi as your development platform, we recommend that you install IoT Explorer on another computer. If you don't want to install IoT Explorer, you can use Azure CLI to perform the same steps.