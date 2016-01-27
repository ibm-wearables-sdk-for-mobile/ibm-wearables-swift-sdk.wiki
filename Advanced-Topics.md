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

* Override `registerForEvents` function will allow you to update the system with new data from the devices sensors and response to systems operations like to turn on/off specific sensor.

The function `registerForEvents` receives parameter of a type `SystemEvents`, using this parameter you can obtain `SensorEvents` for a specific type of sensor. Each `SensorEvents` variable
contains three registration points to communicate with the rest of the system.

1. turnOnCommand - use to register listener for turing the sensor on 
2. turnOffCommand - use to register listener for turing the sensor off 
3. dataEvent - use to update the system with new data that was received from the device


* Override `disconnect` function, that will allow to disconnect from your device

**Example:** register the accelerometer commands and data event 
```swift
override public func registerForEvents(systemEvents: SystemEvents){
        
        //get the accelerometer sensor events
        let accelerometerDataEvents = systemEvents.getSensorEvents(.Accelerometer) 
	
        //register turn on operation
        accelerometerDataEvents.turnOnCommand.addHandler { () -> () in
            //code to turn the accelerometer on
        }
        
        //register turn off operation
        accelerometerDataEvents.turnOffCommand.addHandler { () -> () in
            //code to turn the accelerometer off
        }
}
```