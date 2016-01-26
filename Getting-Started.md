Getting Started
============
Setup
--------

The IBM MobileEdge SDK is packaged as an iOS framework written in Swift.

In order to use it in your project simply import the **IBMMobileEdge.framework** to your existing Xcode project.

Please follow this link for more information on adding a framework within Xcode: https://developer.apple.com/library/ios/recipes/xcode_help-structure_navigator/articles/Adding_a_Framework.html.


MobileEdge Controller
------------------------------

MobileEdgeController class exposes the main APIs for controlling the SDK operations:
 
 - Connect/disconnect to a device
 - Read sensor data
 - Handle the interpretation of the data

To start using the `MobileEdgeController` API, simply create an instance of it, for example:


     let controller = MobileEdgeController();


For more information about the API of the controller see the documentation  
TODO: put documentation link