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

* Override `getSupportedSensors` function to return all the sensor types that the new device supports.

**Example:** return the a list of the supported devices
```swift
override public func getSupportedSensors() -> [SensorType]{
      return [.Accelerometer,.Gyroscope] //And more...
} 
```

* Override `connect` function, that will allow to connect to your device

**Example:** perform connection to custom device 
```swift
override public func connect(connectionStatusDelegate:ConnectionStatusDelegate!){
        super.connect(connectionStatusDelegate)
        
        //make a connection to your device, 
        //use the connectionStatusDelegate to update about the connection status
}
```
Note! - make sure to update about connection status using the connecitonDelegate that you have received in the connect function call.

* Override `disconnect` function, that will allow to disconnect from your device

**Example:** perform disconnection from custom device 
```swift
override public func disconnect(){
        //disconnect from the device
}
```



