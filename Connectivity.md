

Connecting to the device
-----------------------


To connect to the device, simply create an instance of the device's class and call the connect method of the controller.

**Example:** Start the connect process to the SensorTag device
```swift
let sensorTagDevice = SensorTag()
controller.connect(sensorTag)
```

You can delegate the connection status to any class that confirms <tt>ConnectionStatusDelegate</tt>.

	

**Example:** Connecting to a device and handling the delegation of the connection status	 
  




```swift
class ViewController: UIViewController, ConnectionStatusDelegate {
    let controller = MobileEdgeController();
      
    override func viewDidLoad() {
        super.viewDidLoad()

        controller.delegate = self
        sensorTag = SensorTag()
        controller.connect(sensorTag)
    }
      
  func connectionStatusChanged(deviceName: String, withStatus status: ConnectionStatus) {
        
        switch status{
        case .Connected:
            //Succesfull connections to a device
            
        case .Disconnected:
            //Disconation from the device
            
        case .BluetoothUnavailable:
            //Bluetooth of the mobile device is unavalible
            
        case .DeviceUnavailable:
            //The device is unavalible
        }
    }
 }
```
	
	
Read the sensor data
===================


`MobileEdgeController` allows you to read specific sensor data independent of the device type.

To start receiving the sensor data you should follow the following steps

1. Connect to a device.
2. Register a listener to a specific sensor.
3. Turn the specific sensor on.

Sensor types are chosen through `sensors` variable of the <tt>MobileEdgeController</tt>.

The listener data output is sent to the user-defined listener function.


**Example:** Register listener for the accelerometer sensor
```swift 
     //register the listener function
     
     controller.sensors.accelerometer.registerListener(accelerometerDataListener)
     
     //this function will be called each time accelerometer data is changed
     
     func accelerometerDataListener(data: AccelerometerData){ 
         print("Accelerometer Data")
         print("X = \(data.x)")
         print("Y = \(data.y)")
         print("Z = \(data.z)")
     }
```


Note: you can register more that one listener for each type of sensor, and write a custom function for each.


**Example:** Register two different listeners for the temperature sensor
```swift 
     //register the first listener
 
     controller.sensors.temperature.registerListener(temperatureUpdatedUI)
 
     //register the second listener
     
     controller.sensors.temperature.registerListener(temperatureUpdatedAnalytics)
   
     func temperatureUpdatedUI(data: TemperatureData) {
         let temperature = data.temperature  //use the temperature to update the UI}
     
     func temperatureUpdatedAnalytics(data: TemperatureData) {
         let temperature = data.temperature  //use the temperature for analytics}
```

Once you have registered all the listeners to the sensors you are interested in, you can connect to the device and turn the sensors on.

The listeners and their functions will then start to receive data.


**Example:** Connecting to the device and receiving accelerometer data
```swift 
     class ViewController: UIViewController, ConnectionStatusDelegate {
     
         let controller = MobileEdgeController();
     
         override func viewDidLoad() {
             super.viewDidLoad()
     
             controller.delegate = self
      //register the listener function for accelerometer
      controller.sensors.accelerometer.registerListener(accelerometerDataListener)
     
             let sensorTag = SensorTag()
             controller.connect(sensorTag)
             
             //turn the accelerometer sensor on 
             controller.sensors.accelerometer.on()
         }
     
       //this function will be called each time accelerometer data of a sensor 
       //is changed 
       func accelerometerDataListener(data: AccelerometerData){
                 print("Accelerometer Data")
                 print("X = \(data.x)")
                 print("Y = \(data.y)")
                 print("Z = \(data.z)")
             }
     
         func connectionStatusChanged(deviceName: String, 
                                withStatus status: ConnectionStatus) {
     
             switch status {
                 case .Connected:
                     //handle disconnection from the device case .Disconnected:
                     //handle disconnection from the device case .Unavailable:
                     //in case device is unavailable for connection }
         }
     }
```

Define custom connector
===========

[eh: to be completed]
