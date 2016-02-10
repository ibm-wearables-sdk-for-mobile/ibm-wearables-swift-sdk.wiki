Using the Demo Application
-----------------------

The demo application contains an end to end representative example of using IBM Mobile Edge for connecting with a device (TI Sensor Tag) and detection of fall events. It is warmly recommended that you try this app and go over its source code before you start developing your app.

To access the source code simply open `Workspace.xcworkspace` in Xcode. Build an app and test it on an iPhone.

MobileEdge Controller
-----------------------

`MobileEdgeController` class exposes the main APIs for controlling the SDK operations:

* Connect/disconnect to a device
* Read sensors data
* Handle the interpretation of the data


To start using the `MobileEdgeController` API, simply create an instance of it, for example:

```swift
let controller = MobileEdgeController();
```

#### API Overview

`MobileEdgeController` manages the connection flow to a device for you.
For each device that IBM Mobile Edge supports there is a dedicated class that


#### Reading sensors data
To read the sensors data from your device you should use the `sensors` variable of the  
`MobileEdgeController` is will allow you to register notifications about data changes in a similar way 
for all the devices.

#### Interpretate the data 
For more information about the API of the controller see the following sections