# Monitoring Solution

![Azure IoT suite](https://docs.microsoft.com/fr-fr/azure/iot-suite/media/iot-suite-what-are-preconfigured-solutions/remote-monitoring-arch1.png)
> https://docs.microsoft.com/fr-fr/azure/iot-suite/iot-suite-what-are-preconfigured-solutions

## Useful links

* All SDKs for IoT development: [https://github.com/Azure/azure-iot-sdks](https://github.com/Azure/azure-iot-sdks)
* Examples for Azure on Github: [https://github.com/Azure-Samples?language=javascript&page=1](https://github.com/Azure-Samples?language=javascript&page=1)
* Command CLI for the windows IOT portal (raspberry pi):
    * [https://developer.microsoft.com/en-us/windows/iot/docs/commandlineutils](https://developer.microsoft.com/en-us/windows/iot/docs/commandlineutils)
    * [https://developer.microsoft.com/en-us/windows/iot/docs/powershell](https://developer.microsoft.com/en-us/windows/iot/docs/powershell)
* Bringing Node.js to Windows 10 IoT Core: [https://blogs.windows.com/buildingapps/2015/05/12/bringing-node-js-to-windows-10-iot-core/#emg9TlgLltRuDXIv.97](https://blogs.windows.com/buildingapps/2015/05/12/bringing-node-js-to-windows-10-iot-core/#emg9TlgLltRuDXIv.97)

## Documentations:

### Node.js:
* IoTHub: 
    * [https://docs.microsoft.com/en-us/nodejs/api/overview/azure/iot-hub?view=azure-node-2.0.0](https://docs.microsoft.com/en-us/nodejs/api/overview/azure/iot-hub?view=azure-node-2.0.0)
    * [https://docs.microsoft.com/fr-fr/azure/iot-hub/](https://docs.microsoft.com/fr-fr/azure/iot-hub/)

## Installation:

### Nodejs and npm: 
We are using the .js sdk of azure for service, device and edge (gateway). Install node.js and npm from [https://nodejs.org/en/](https://nodejs.org/en/)

### iothub-explorer: 
A [CLI tool to manage device identities in your IoT hub registry](https://github.com/azure/iothub-explorer), send and receive messages and files from your devices, and monitor your IoT hub operations. Tutorials:
* [https://docs.microsoft.com/fr-fr/azure/iot-hub/iot-hub-explorer-cloud-device-messaging](https://docs.microsoft.com/fr-fr/azure/iot-hub/iot-hub-explorer-cloud-device-messaging)
* [https://docs.microsoft.com/fr-fr/azure/iot-hub/iot-hub-device-management-iothub-explorer](https://docs.microsoft.com/fr-fr/azure/iot-hub/iot-hub-device-management-iothub-explorer)

### iothub-diagnostics:
This [tool](https://github.com/Azure/iothub-diagnostics) is provided to help diagnose issues with a device connecting to Azure IoT Hubs.

## Tutorials

* [https://sandervandevelde.wordpress.com/2017/06/26/azure-functions-as-watchdog-for-missing-telemetry-or-devices/](https://sandervandevelde.wordpress.com/2017/06/26/azure-functions-as-watchdog-for-missing-telemetry-or-devices/)
* [Sample code](https://docs.microsoft.com/en-us/nodejs/azure/node-samples-services-iot?view=azure-node-2.0.0) for using Azure messaging and IoT with Node.js