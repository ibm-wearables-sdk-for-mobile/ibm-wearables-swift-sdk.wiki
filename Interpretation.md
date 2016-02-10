# Overview
Data interpretation is the process that turns raw data coming from Wearable devices into insights on the user's current situation, context, activity, mood and more.

After you've successfully connected with the device and managed to get the necessary data, the next step would usually be  interpreting that data.
Data Interpretation requires the utilization of an interpretation algorithm. You can either use one of the readily available algorithms (Fall Detection and Excessive Temperature Detection) or utilize the SDK to build your own custom interpretation code.

# Interpreting Raw Data using an existing algorithm

To interpret the data you should register interpretation classes using the <tt>MobileEdgeController</tt> class. This normally requires three steps:

1. Create an instance of your interpretation class.
2. Register a listener to the newly created instance to receive notifications when interpretation occurs.
3. Register the new created interpretation class in the system using the `MobileEdgeController`.

The registration of the interpretation class can be achieved using a single call to the `registerInterpretation` method of the `MobileEdgeController`.

**Example:** Registering `FallDetection` interpretation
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

Defining a custom interpretation algorithm
==========================================
Please refer to the [[Custom Interpretations]] section.
