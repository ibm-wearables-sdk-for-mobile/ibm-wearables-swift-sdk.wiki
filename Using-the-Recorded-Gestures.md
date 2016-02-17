Once you received a .js gesture file url from the record application, save it to your local disk and follow next steps to integrate it into your application.


* Copy the .js file into your project 

you can include the file in any directory you want, just drag and drop the .js file in your project.


* Create instance of let `Classification` class and you the `MobileEdgeController` instance to register it in the systems

**Example:** Register new instance of `Classification` class 
```swift
let classification = Classification()

//use the Mobile Edge controller to register the classification
controller.registerInterpretation(classification)
```

* Load your .js file into the classification algorithm

Use the a function named `loadGesturesByFilePath` to load all the gestures you have.

**Example:** Load the gesture files in runtime 
```swift
//provide a full file paths to all the gesture files
let allGestures = ["file_path_1","file_path_2"]

classification.loadGesturesByFilePath(allGestures)
```


* Register listener to get notification about detected gesture

At this point classification algorithm will send notification about detected gestures, provide a listener to handle custom action once a gesture will be detected. 

**Example:** Register listener 
```swift
//register the listener
classification.registerListener(onGestureDetected)

//this method will be called every time some gesture is detected
func onGestureDetected(additonalInfo: AnyObject!) {

   //get the detected gesture name
   let gestureName = additonalInfo["recognized"] as? String

   //get the detected gesture likelihood 
   let score = additonalInfo["score"] as? Int

   //get information about other gestures
   let otherInfo = additonalInfo["others"] as? String

   //make custom actions in your application ... 
}

```

* Set custom sensitivity values
If you have made changes in the default sensitivity values during your testing phase, you will need to update those values also in your application.

For the following example lets assume you want to set a sensitivity value of 1.54 to a gesture named "HandUp"

**Example:** Set non-default value to a specific gesture
```swift
var sensitivityValues = Dictionary<String,Double>()
        
//set the value for "HandUp" gesture
sensitivityValues["HandUp"] = 1.54

//update the classification with custom values
classification.setSensitivity(sensitivityValues)

```

 