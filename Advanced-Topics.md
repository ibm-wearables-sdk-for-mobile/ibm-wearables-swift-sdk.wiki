How to Create Custom Connector
===========

Each new connector in the system must extend the base `DeviceConnector` class.

Follow those steps:


* update the name of the new device using the `deviceName` property. 
it is recommended to update the name of the device using the contractor of the connector.

**Example:** Update the device name in the custom connector
```swift
public class CustomExampleConnector : DeviceConnector{
    public override init(){
        super.init()
        self.deviceName = "New Device Name"
    }
} 
```

* Override function named `getSupportedSensors` to return all the sensor types that the new device supports.

**Example:** return the a list of the supported devices
```swift
override public func getSupportedSensors() -> [SensorType]{
      return [.Accelerometer,.Gyroscope] //And more...
} 
```


* 