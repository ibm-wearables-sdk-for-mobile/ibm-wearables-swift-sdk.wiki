Using the Demo Application
-----------------------
The demo application contains an end to end example of using IBM Mobile Edge, it is a good idea to run it at least once before starting to integrate the `IBMMobileEdge.framework` in your project.

To start using the app simply open the `Workspace.xcworkspace` 


Using the IBM Mobile Edge Framework in your project
-----------------------

The IBM MobileEdge SDK is packaged as an iOS framework written in Swift.

In order to use it in your project you should perform the following steps:

1. Import the `IBMMobileEdge.framework` to your existing Xcode project.
Please follow this link for more information on adding a framework within Xcode: https://developer.apple.com/library/ios/recipes/xcode_help-structure_navigator/articles/Adding_a_Framework.html

2. Add the framework to the 'Embedded Binaries' section of your application target.
Select your application target, under the 'Embedded Binaries' section click the '+' button
and select the IBMMobileEdge.frameworkiOS file


Using Non Default Connectors 
-----------------------
Currently IBM Mobile Edge framework supports three types of devices
TI SensorTag, Microsoft Band, Gemsens.

The Microsoft Band and the Gemsense devices require a use of external SDK

#### Using Microsoft Band
1. Please follow the official documentation to download and setup your project to use the Microsoft Band SDK.
https://developer.microsoftband.com/bandSDK 
2. Copy the Microsoft Band Connector (`MicrosfotBand.swift` file under the `Connectors` folder) to your project.


#### Using Gemsense
1. Please follow the official documentation to download and setup your project to use the Gemsense SDK.
http://developers.gemsense.cool/ 
2. Copy the Gemsense Connector (`Gemsense.swift` file under the `Connectors` folder) to your project.
