How to Create Custom Connector
===========

Each new connector in the system must extend the base `DeviceConnector` class.

Follow those steps:
1. update the name of the new device using the `deviceName` property. 
it is recommended to update the name of the device using the contractor of the connector.

**Example:** Update the device name in the custom connector
```swift
public class CustomExampleConnector : DeviceConnector{
    public override init(){
        super.init()
        self.deviceName = "New Device Name"
    }
}


2. Override function named `getSupportedSensors` to return all the sensor types that the new device supports.
 
```

public override init(){
        super.init()
        self.deviceName = "Microsoft Band"
        MSBClientManager.sharedManager().delegate = self
    }



Registration of an interpretation usually requires three steps:

1. Create an instance of your interpretation class.
2. Register a listener to the new created instance to receive notifications when interpretation occurs.
3. Register the new created interpretation class in the system using the `MobileEdgeController`.


The registration of the interpretation class can be achieved using a single call to the `registerInterpretation` method of the `MobileEdgeController`.

**Example:** Registering Fall Detection Interpretation
```swift 
//create new instance of the 'FallDetection' class 
let fallDetection = FallDetection()

//register an instance of 'FallDetection' with listener function 'fallDetected'
controller.registerInterpretation(fallDetection, withListener: fallDetected)
     
//this function will be called when a fall of the device is detected
func fallDetected(additonalInfo: AnyObject!) {
     print("A fall of the device was detected!")     
}
```
