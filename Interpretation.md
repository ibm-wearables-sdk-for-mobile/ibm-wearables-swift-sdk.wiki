

After a successful connection to the device and turning on the sensors, you can interpret the data that is received from device.

To interpret the data you can register interpretation classes using the <tt>MobileEdgeController</tt> class.

Registration of the Interpretation class
===========
Registration of an interpretation usually requires three steps:

1. Create an instance of your interpretation class.
2. Register a listener to the new created instance to receive notifications when interpretation occurs.
3. Register the new created interpretation class in the system using the `MobileEdgeController`.


The registration of the interpretation class can be achieved using a single call to the `registerInterpretation` method of the `MobileEdgeController`.

**Example:** Registering Fall Detection Interpretation
```swift 
//create new instance of the 'FallDetection' class and register it with 
//the listener function 'fallDetected' as defined below
    
     controller.registerInterpretation(FallDetection(), withListener: fallDetected)
     
     
     //this function will be called when a fall is detected
     
     func fallDetected(additonalInfo: AnyObject!) {
     
     print("A fall of the device was detected!")
     
     }
```

Define a custom interpretation
=============================

You can define your own interpretation classes and register them using the <tt>MobileEdgeController</tt> class.

To create a new interpretation class, follow these steps:

1. Create a class that extends the `BaseInterpretation` class.
2. Initialize your class with a name relevant to the type of interpretation (for example "High Temperature Detection").
3. Register listeners for the sensors required by your interpretation.
4. Implement the logic of the interpretation.

To understand the process of defining a new custom interpretation, let's create a new interpretation `HighTemperatureDetection`.

**Description of the interpretation:** Identify a situation of high temperature (occurs when the temperature measured by the sensor exceeds 80°F).


**Example:** `HightTemperatureDetection` class
```swift 
     //Step 1: create class that extends BaseInterpretation
     class HighTemperatureDetection : BaseInterpretation {
         init(){
            //Step 2: initialize the class using a custom interpretation name
      super.init(interpretationName: "High Temperature Detection")
         }
     
         //Step 3: register the interpretation to use the temperature sensor
      override func registerForEvents(sensors: Sensors) {
             sensors.temperature.registerListener(temperatureDataChanged)
         }
     
         //Step 4: implement the logic of the interpretation
      func temperatureDataChanged(data:TemperatureData){        
             if (data.temperature > 80){
                 notifyResult()  //calls the interpretation listener
      }
         }
     
     }
```

Once you have created your custom interpretation, you can register it as described in the previous section.

 **Example:** Define custom <tt>HighTemperatureDetection</tt> interpretation
 
```swift
     //create new instance of the HighTemperatureDetection class 
     //and register it with the listener function highTemperatureDetected
     
     controller.registerInterpretation(HighTemperatureDetection(), 
            withListener: highTemperatureDetected)
     
     
     //this function will be called once the temperature of the device exceeds 80°F
     
     func highTemperatureDetected(additonalInfo: AnyObject!) {
     
     print("The temperature of the device exceeds 80°F")
     
     }
```

