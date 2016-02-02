# Pre-requisites
Xcode 7.1 or higher


# Key Resources provided


## Device Connectors

Each device connector supports a specific physical Wearable/Nearable device. For example, the device connector `SensorTag` class supports the Texas Instruments SensorTag device.

 `` let sensorTag = SensorTag() ``

(eh: add the list of all connectors)

## Sensors

Each device can have several sensors. The `sensors` class defines a number of types as variables for connecting to and collecting and processing data from the different sensors. For example the `accelerometer` sensor measures acceleration. It is supported by the `SensorTag()` device and it may be supported by other devices as well.

    controller.sensors.accelerometer.registerListener(accelerometerDataListener)


## Interpretations

Each interpretation algorithm processes the sensors' data using an interpretation algorithm for identifying a specific situation. For example, the `FallDetection()` class identifies a device fall event based on analysis of motion data coming from an accelerometer sensor.

    controller.registerInterpretation(FallDetection(), withListener: fallDetected)

The `BaseInterpretation` class provides methods that help building interpretation algorithms.  The `FallDetection()` class, for example, is a subclass of the `BaseInterpretation` class.

(eh: add the list of all Interpretations and what each one requires)
(eh: add the abstraction layer and how it works)
(eh: describe what BaseInterpretation does)
