# Project description
## Common informations

The PS.FritzBox.API is a library of classes for accessing AVM Fritz!Box devices by using the TR-064 API. It's based on sending SOAP-messages to the device. Currently the following TR-064 interfaces are available:

## Using the API

The usage of the API is very simple. For each TR-064 interface there is a client class providing methods for accessing informations from the device and perform actions on the device.

A simple example for accessing the online monitor informations of the AVM Fritz!Box is:

```c#
WANCommonInterfaceConfigClient client = new WANCommonInterfaceConfigClient("https://fritz.box", 10000);
client.UserName = "inflames2k";
client.Password = "mysecret";

OnlineMonitorInfo monitor = await client.GetOnlineMonitorAsync(0);
```

## API Description

* [[DeviceInfoClient|DeviceInfoClient]]
* [[DeviceConfigClient|DeviceConfigClient]]