Using the Demo Application
-----------------------

The demo application contains an end-to-end representative example of using IBM MobileEdge for connecting to a device (TI Sensor Tag) and detection of fall events. It is strongly recommended that you try this app and go over its source code before you start developing your app.

To access the source code simply open `Workspace.xcworkspace` in Xcode, then navigate to the `DemoApp` target and update the `Bundle Identifier` as needed.

![bundleidentifier-01](https://cloud.githubusercontent.com/assets/13234255/13212798/bc5b945a-d94c-11e5-96e0-de7bbe992c2a.png)


Build an app (DemoApp scheme) and test it on a **physical** iPhone device (iPhone simulator is not supported).

MobileEdge Controller
-----------------------

`MobileEdgeController` class exposes the main APIs for controlling the SDK operations:

* Connect/disconnect to a device
* Read the sensor's data
* Handle the interpretation of the data


To start using the `MobileEdgeController` API, simply create an instance of it, for example:

```swift
let controller = MobileEdgeController();
```

#### API Overview

`MobileEdgeController` manages the connection flow to a device for you.
The main use of the connection is handled by single function named `connect`, this function receives
a device based class (called Connector) that is responsible for a connection to a specific device.

**Example:** connecting to a different types of devices 
```swift
controller.connect(SensorTag()) //Start a connection to a Sensor Tag device
//Or
controller.connect(MicrosoftBand()) //Start a connection to a Microsoft Band device
//Or 
controller.connect(Gemsense()) //Start a connection to a Gemsense device

```


#### Reading sensors data
To read the sensor's data from your device you should use the `sensors` variable of the  
`MobileEdgeController`. It will allow you to register notifications about data changes in a similar way 
for all the devices.


#### Interpretation of the data
Usually after your successful connection to a device, you want to get notifications when 
the interpretation of the sensor's data changes (like Heart Rate increased dramatically, Temperature dropped below some point etc..)
IBM Mobile Edge allows you to create and register a custom logic classes (named Interpretations) that notify you about variety of recognized data changes. 


For more information about the API of the controller see the following sections.