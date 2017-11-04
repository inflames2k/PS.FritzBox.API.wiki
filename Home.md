# Project description
## Common informations

The PS.FritzBox.API is a library of classes for accessing AVM Fritz!Box devices by using the TR-064 API. It's based on sending SOAP-messages to the device. Currently the following TR-064 interfaces are available:

* DeviceConfig ([AVM Description](https://avm.de/fileadmin/user_upload/Global/Service/Schnittstellen/deviceconfigSCPD.pdf))
* DeviceInfo ([AVM Description](https://avm.de/fileadmin/user_upload/Global/Service/Schnittstellen/deviceinfoSCPD.pdf))
* WANCommonInterfaceConfig ([AVM Description](https://avm.de/fileadmin/user_upload/Global/Service/Schnittstellen/wancommonifconfigSCPD.pdf))
* WANPPPConnection ([AVM Description](https://avm.de/fileadmin/user_upload/Global/Service/Schnittstellen/wanpppconnSCPD.pdf))

Usage descriptions for the single interfaces will be available soon.

## Using the API

The usage of the API is very simple. For each TR-064 interface there is a client class providing methods for accessing informations from the device and perform actions on the device.

A simple example for accessing the online monitor informations of the AVM Fritz!Box is:

```c#
WANCommonInterfaceConfigClient client = new WANCommonInterfaceConfigClient("https://fritz.box", 10000);
client.UserName = "inflames2k";
client.Password = "mysecret";

OnlineMonitorInfo monitor = await client.GetOnlineMonitor(0);
```