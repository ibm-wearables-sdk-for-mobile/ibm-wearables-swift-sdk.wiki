Once you received a .js gesture file url from the record application, save it to your local disk and follow next steps to integrate it into your application.


* Copy the .js file into your project (you can include the file in any directory you want)


* Create instance of let `Classification` class and you the `MobileEdgeController` instance to register it in the systems

**Example:** Register new instance of `Classification` class 
```swift
let classification = Classification()

//use the Mobile Edge controller to register the classification
controller.registerInterpretation(classification)
```


`MobileEdgeController` class exposes the main APIs for controlling the SDK operations:

* Connect/disconnect to a device
* Read sensors data
* Handle the interpretation of the data


To start using the `MobileEdgeController` API, simply create an instance of it, for example:

