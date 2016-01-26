Introduction
==========
Purpose
-----------

This SDK facilitates the development of iOS apps that utilize Wearable or Nearable Devices. It helps developing those apps in just a fraction of the time and requiring only minimal knowledge of the Wearable/Nearable domain.

 It handles these key aspects of utilizing these devices:

  1. Connecting to the Wearable/Nearable Devices.
  2. Retrieving data from a specific sensor.
  3. Making the data available in a standard way regardless of the sensor's make.
  4. Interpreting raw data and identifying meaningful situations that can be acted upon.

Scope
===


{|style="width: 100%; font-size:70%" 
!Domain
!Features
!Details
|-
|rowspan="9"|Device Connectivity
|rowspan="2"|Device Connectivity SDK
|1. Facilitates connectivity with Bluetooth Smart (also known as Bluetooth Low Energy or BLE) devices.
|-
|2. Retrieves the raw data of the devices’ sensors.
|-


|rowspan="4"|Ready-made connectors to the following devices:
|1.  Texas Instruments SensorTag
|-
|2. Microsoft Band
|-
|3. GemSense
|-
|4.  Future: Apple Watch
|-


|rowspan="2"|Extensibility
|1. A developer can utilize the SDK to build a custom connector in order to connect with other BLE devices.
|-
|2. A code sample is provided.
|-

|Data dictionary
|Allows standardized utilization of inconsistently formatted data coming from different sensors while minimizing the burden on the developer.


|-
|rowspan="6"|Data Interpretation
|Interpretation SDK
|Facilitates the identification of real world phenomena from raw data.
|-


|rowspan="2"|Ready-made interpreters
|1.  Fall Detection
|-
|2. TBD
|-


|rowspan="2"|Extensibility
|1. A developer can utilize the SDK to build a custom interpretation algorithm in order to identify different types of phenomena.
|-
|2. A code sample is provided.
|-

|Future: Gesture Recognition algorithm engine
|Employs a cloud service to analyze a recorded flow of data  and generate an algorithm for identifying when the recorded gesture takes place.
|-

|-

|}

Pre-requisites
-------------
Xcode 7.1 or higher


Key Resources provided
===================

Device Connectors
-------------------------
Each device connector supports a specific physical Wearable/Nearable device. For example, the device connector `SensorTag` class supports the Texas Instruments SensorTag device.


     let sensorTag = SensorTag()

[eh: add the list of all connectors]
Sensors
-----------
Each device can have several sensors. The `sensors` class defines a number of types as variables for connecting to and collecting and processing data from the different sensors. For example the `accelerometer` sensor measures acceleration. It is supported by the `SensorTag()` device and it may be supported by other devices as well.

    controller.sensors.accelerometer.registerListener(accelerometerDataListener)


Interpretations
---------------------
Each interpretation algorithm processes the sensors' data using an interpretation algorithm for identifying a specific situation. For example, the `FallDetection()` class identifies a device fall event based on analysis of motion data coming from an accelerometer sensor.

    controller.registerInterpretation(FallDetection(), withListener: fallDetected)

The `BaseInterpretation` class provides methods that help building interpretation algorithms.  The `FallDetection()` class, for example, is a subclass of the `BaseInterpretation` class.

[eh: add the list of all Interpretations and what each one requires]

[eh: describe what BaseInterpretation does]

------------------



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
Connectivity
==========
Connecting to the device
----------------------------------

To connect to the device, simply create an instance of the device's class and call the connect method of the controller. For example:

    let sensorTagDevice = SensorTag()
    controller.connect(sensorTag)


You can delegate the connection status to any class that confirms `ConnectionStatusDelegate`.

	

> **Example:** Connecting to a device and handling the delegation of the connection status	 
> 
>     class ViewController: UIViewController, ConnectionStatusDelegate {
>         let controller = MobileEdgeController();
>     
>         override func viewDidLoad() {
>             super.viewDidLoad()
>     
>      controller.delegate = self
>             sensorTag = SensorTag()
>             controller.connect(sensorTag)
>         }
>     
>        func connectionStatusChanged(deviceName: String, withStatus status: ConnectionStatus) {
>     
>             switch status {
>             case .Connected:    //handle successful connection to the device
>     
>             case .Disconnected: //handle disconnection from the device
>     
>             case .Unavailable:  //can't connect to the device
>     
>             }
>         }
>     }

	
	
Read the sensor data
-----------------------------

`MobileEdgeController` allows you to read specific sensor data independent of the device type.

To start receiving the sensor data you should follow the following steps

    1. Connect to a device.
    2. Register a listener to a specific sensor.
    3. Turn the specific sensor on.

Sensor types are chosen through `sensors` variable of the `MobileEdgeController`.

The listener data output is sent to the user-defined listener function.


> Example: Register listener for the accelerometer sensor
> 
>     //register the listener function
>     
>     controller.sensors.accelerometer.registerListener(accelerometerDataListener)
> 
>     
>     //this function will be called each time accelerometer data is changed
>     
>     func accelerometerDataListener(data: AccelerometerData){ 
>         print("Accelerometer Data")
>         print("X = \(data.x)")
>         print("Y = \(data.y)")
>         print("Z = \(data.z)")
>     }



Note: you can register more that one listener for each type of sensor, and write a custom function for each.


> **Example:** Register two different listeners for the temperature sensor
> 
>     //register the first listener
> 
>     controller.sensors.temperature.registerListener(temperatureUpdatedUI)
> 
>     //register the second listener
>     
>     controller.sensors.temperature.registerListener(temperatureUpdatedAnalytics)
> 
> 
>     func temperatureUpdatedUI(data: TemperatureData) {
>         let temperature = data.temperature  //use the temperature to update the UI}
>     
>     func temperatureUpdatedAnalytics(data: TemperatureData) {
>         let temperature = data.temperature  //use the temperature for analytics}

 
Once you have registered all the listeners to the sensors you are interested in, you can connect to the device and turn the sensors on.

The listeners and their functions will then start to receive data.


> **Example:** Connecting to the device and receiving accelerometer data
> 
>     class ViewController: UIViewController, ConnectionStatusDelegate {
>     
>         let controller = MobileEdgeController();
>     
>         override func viewDidLoad() {
>             super.viewDidLoad()
>     
>             controller.delegate = self
>      //register the listener function for accelerometer
>      controller.sensors.accelerometer.registerListener(accelerometerDataListener)
>     
>             let sensorTag = SensorTag()
>             controller.connect(sensorTag)
>             
>             //turn the accelerometer sensor on 
>             controller.sensors.accelerometer.on()
>         }
>     
>       //this function will be called each time accelerometer data of a sensor 
>       //is changed 
>       func accelerometerDataListener(data: AccelerometerData){
>                 print("Accelerometer Data")
>                 print("X = \(data.x)")
>                 print("Y = \(data.y)")
>                 print("Z = \(data.z)")
>             }
>     
>         func connectionStatusChanged(deviceName: String, 
	>             withStatus status: ConnectionStatus) {
>     
>             switch status {
>                 case .Connected:
>                     //handle disconnection from the device case .Disconnected:
>                     //handle disconnection from the device case .Unavailable:
>                     //in case device is unavailable for connection }
>         }
>     }

Define custom connector
-----------------------------------
[eh: to be completed]


Interpretation
===============

After a successful connection to the device and turning on the sensors, you can interpret the data that is received from device.

To interpret the data you can register interpretation classes in the `MobileEdgeController` class.
Register interpretation
----------------------

Registration of an interpretation usually requires two steps:

1. Register the interpretation class in the `MobileEdgeController`.
2. Register the interpretation listener  to receive notifications when interpretation occurs.


Both of these steps can be achieved using a single call to the `registerInterpretation` method of the `MobileEdgeController` class

> **Example:** Registering Fall Detection Interpretation
> 
>     //create new instance of the 'FallDetection' class and register it with 
>     //the listener function 'fallDetected' as defined below
>     
>     controller.registerInterpretation(FallDetection(), withListener: fallDetected)
>     
>     
>     //this function will be called when a fall is detected
>     
>     func fallDetected(additonalInfo: AnyObject!) {
>     
>     print("A fall of the device was detected!")
>     
>     }

Define a custom interpretation
----------------------------------------

You can define your own interpretation classes and register them using the `MobileEdgeController` class.

 To create a new interpretation class, follow these steps:
 1. Create a class that extends the `BaseInterpretation` class.
 2. Initialize your class with a name relevant to the type of interpretation (for example "High Temperature Detection").
 3. Register listeners for the sensors required by your interpretation.
 4. Implement the logic of the interpretation.

To understand the process of defining a new custom interpretation, let's create a new interpretation `HighTemperatureDetection`.

**Description of the interpretation:** Identify a situation of high temperature (occurs when the temperature measured by the sensor exceeds 80°F).


> **Example:** `HightTemperatureDetection` class
> 
>     //Step 1: create class that extends BaseInterpretation
>     class HighTemperatureDetection : BaseInterpretation {
>         init(){
>            //Step 2: initialize the class using a custom interpretation name
>      super.init(interpretationName: "High Temperature Detection")
>         }
>     
>         //Step 3: register the interpretation to use the temperature sensor
>      override func registerForEvents(sensors: Sensors) {
>             sensors.temperature.registerListener(temperatureDataChanged)
>         }
>     
>         //Step 4: implement the logic of the interpretation
>      func temperatureDataChanged(data:TemperatureData){        
>             if (data.temperature > 80){
>                 notifyResult()  //calls the interpretation listener
>      }
>         }
>     
>     }


Once you have created your custom interpretation, you can register it as described in the previous section.

> **Example:** Define custom `HighTemperatureDetection` interpretation
> 
>     //create new instance of the 'HighTemperatureDetection' class 
>     //and register it with the listener function 'highTemperatureDetected'
>     
>     controller.registerInterpretation(HighTemperatureDetection(), 
>            withListener: highTemperatureDetected)
>     
>     
>     //this function will be called once the temperature of the device exceeds 80°F
>     
>     func highTemperatureDetected(additonalInfo: AnyObject!) {
>     
>     print("The temperature of the device exceeds 80°F")
>     
>     }














