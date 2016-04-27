The source code of the Gesture Recording and Testing app is included in this Github repository. Use Xcode to build the app based on the source code provided.

To access the source code simply open `Workspace.xcworkspace` in Xcode, then navigate to the `RecordApp` target and update the `Bundle Identifier` to a relevant value.

![bundleidentifierrecord-01](https://cloud.githubusercontent.com/assets/13234255/13213255/35c14436-d950-11e5-84cf-ab9c8f2cf2d7.png)

Add the framework to the 'Embedded Binaries' section of your application target.
Select your application target, under the 'Embedded Binaries' section. Click the '+' button
and select the `IBMMobileEdge.frameworkiOS` file.


### Connector setup
By default the Recording Application does not include any connectors. To start using the application import one or more connectors into your application.
If you want to utilize the connectors for Microsoft Band or to Gemsense, please follow the instructions detailed here: '[Using 3rd party SDKs](https://github.com/ibm-wearables-sdk-for-mobile/ios/wiki/Setup)'.


Once you have added a connector to the project, update the application code so that it will be available for selection during the connection phase.

A list of available connectors of the application is accessed by `applicationConnectors` array of `AppDelegate` class.
To add your connector simply update the array with an instance of your connector.


**Example:** Update the application to use Microsoft Band and Gemsense connectors (in `AppDelegate.swift` file)
```swift
//list of available connectors in the application
static var applicationConnectors:[DeviceConnector] = [MicrosoftBand(), Gemsense()]
```

Note: Usually only one connector is needed in an application.


### Activation
The app contacts a web service to generate the gesture recognition algorithm for your recorded movements. To use it, you need to obtain your free activation code at http://wearables.mybluemix.net/