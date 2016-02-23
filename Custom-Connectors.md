# Overview
Some connectors are provided by the framework. However if you want to utilize a Wearable Device with no provided connector, you may use the SDK to create your own.

# How to create a custom connector
Each new connector must extend the base `DeviceConnector` class.

To create a custom connector follow these steps:

* update the name of the new device using the `deviceName` property. 
It is recommended to update the name of the device using the constructor of the connector.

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

**Example:** return the a list of supported devices
```swift
override public func getSupportedSensors() -> [SensorType]{
      return [.Accelerometer,.Gyroscope] //And more...
} 
```

* Override `connect` function, that will allow you to connect to your device

**Example:** Connect to a custom device 
```swift
override public func connect(connectionStatusDelegate:ConnectionStatusDelegate!){
        super.connect(connectionStatusDelegate)
        
        //make a connection to your device, 
        //use the connectionStatusDelegate to update about the connection status
}
```
*Note: Make sure to update the connection status using the `connectionStatusDelegate` that was returned by the connect function call.*

* Override the `disconnect` function to disconnect from your device

**Example:** perform disconnection from custom device 
```swift
override public func disconnect(){
        //disconnect from the device
}
```

* Override the `registerForEvents` function to update the system with new data from the device's sensors and response to systems operations like to turn on/off specific sensor.

The function `registerForEvents` receives parameter of a type `SystemEvents`. Using this parameter you can obtain `SensorEvents` for a specific type of sensor. Each `SensorEvents` variable
contains three registration points to communicate with the rest of the system:

1. `turnOnCommand` - Registers the listener for turning the sensor on 
2. `turnOffCommand` - Registers the listener for turning the sensor off 
3. `dataEvent` - Updates the system with new data that was received from the device

**Example:** Register the accelerometer commands and data event 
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

Usually you will want to save the `accelerometerDataEvents` to trigger updates about newly received data from the accelerometer sensor of your device.

Let's suppose your implementation has a function callback for when the accelerometer data from your device changes (let's call it `onAccelerometerDataChanged`). This function should trigger updates about the newly received data using the `accelerometerDataEvents.dataEvent.trigger` function.

 **Example:** Trigger updates about changes in accelerometer sensor 
```swift
//this is private function in your custom implementation, make sure this function
//is called every time accelerometer data of your device changes 
func onAccelerometerDataChanged(rawData:AnyObject){

     //instance will hold the accelerometer data in system format
     let accelerometerData = AccelerometerData()
        
     //convert your raw data to systems data units
     accelerometerData.x = //get the x value from your 'rawData' parameter
     accelerometerData.y = //get the y value from your 'rawData' parameter
     accelerometerData.z = //get the z value from your 'rawData' parameter
     
     //trigger event about the change in the accelerometer data
     accelerometerDataEvents.dataEvent.trigger(accelerometerData)
}
```