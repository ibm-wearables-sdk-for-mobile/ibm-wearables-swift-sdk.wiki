Overview
-----------------------

**Achieving exciting outcomes requires that you understand a few simple principles and good practices. We strongly recommend that you read this guide thoroughly before starting.**


This technology allows your app to recognise different movements the user is performing and react accordingly.

Some usage examples:

1. A worker in a noisy environment can raise his arm to signal a crane operator to stop.
1. Make sure kids are brushing their teeth
1. Remind people to drink water (but only if they haven't done that recently!)
1. Turn on the lights with a wave of a hand

… and many more, just let your imagination run wild!

Unlike other technologies that confine you to a specific set of movements, our solution is based on very flexible machine learning, allowing you to identify gestures of your choice.


How it works
--------------------
First, you use our GREAT (Gesture REcording And Testing app) to record a set of repeating movements. The recording is then sent to our cloud service that analyses the recording and sends you back an algorithm that can identify the recorded movement. You may use our app also for testing and fine-tuning the algorithm. When you are satisfied with the result, you can download the algorithm and make it part of the app you build.


What to expect
--------------------
You are getting the opportunity to experience an emerging technology that is still under development.

As this is not an officially released product, and as improvements are underway, your experience might still not be ideal. However, after some iterations and fine-tuning, you should manage to achieve useful outcomes.


Using the application
--------------------
#### Activation
The app contacts a web service to generate the gesture recognition algorithm for your recorded movements. To use it, you need to obtain your free activation code at http://wearables.mybluemix.net/

#### Connecting with a wearable device
You may use any device that has an available connector to our framework (currently you may use TI Sensor Tag, Microsoft Band or GemSense).

Make sure your device is up and running (some devices, such as Microsoft Band, require that you first pair them with the phone using the device manufacturer's app).

To connect with a device, select it from the list and tap 'Connect'.
	
<img src="https://cloud.githubusercontent.com/assets/16938963/13077468/a1607574-d4c1-11e5-9554-7a291212dde5.png" width="250">


#### Recording a Gesture
Tap the '+' button to record your gesture. Fill-in a name and tap 'Start Recording'

<img src="https://cloud.githubusercontent.com/assets/16938963/13077471/a7d1e21c-d4c1-11e5-8a29-f3ff1f27e8a2.PNG" width="250">

Make sure you are ready to start performing the gesture. You will have a 3 seconds countdown and then you must start immediately.

_Tip: you must start your movement exactly when the countdown ends. Otherwise, the system may consider the 'resting' period prior to the gesture as part of the gesture itself, leading to unfavorable results (for example, in some cases it might think you are performing the gesture when you are actually in rest)._

_TIP: A Gesture should take up to 3 seconds to complete, ideally 1 to 2 seconds._

A Gesture should be clear and distinctive and at the same time natural and ordinary. Avoid highly delicate movements and 'robotic', uncommon movements.

When you've completed the gesture, tap the 'End' button.

<img src="https://cloud.githubusercontent.com/assets/16938963/13077475/ac4bf378-d4c1-11e5-9227-a9a81468582d.png" width="250">

_Tip: Be ready with your finger close to the 'End' button and tap it 'End' exactly when the gesture is completed. Again, being late may lead to unfavorable results. Train yourself a few times or consider asking somebody tap the button for you._

Your gesture will now be validated to make sure it has been captured appropriately.

#### Next Iteration
You will now be asked to perform the gesture again. Each of these repetitions is called 'Iteration'. To assure satisfactory results, you must record at least 4 Iterations. 5 to 10 iterations may in some cases yield even better results.

Perform the next iterations just the way you did the previous ones.

_Tip: Avoid moving in a forced, unnatural or artificial way. If you perform gestures the way you use to, it will be much easier for you to repeat them similarly in the next iterations. Make sure you are calm, and avoid tension as it leads to forced and 'robotic' movements._

When you completed all the iterations, tap 'Finish Recording'. Your recording will now be sent to a web service that will analyze it and prepare a corresponding algorithm for you.

If you want to use the algorithm in your application, you should download it using the link shown. Click here (link to relevant chapter) to learn make the algorithm part of in your app.

(Cirill - we need to have a chapter on that, + how to set threshold when in your app)



#### Testing Gestures
Test your gestures to see how they are recognized and to fine-tune  some parameters.

Tap 'Test' to start. You may also delete a gesture by left-swiping on it or edit its threshold by tapping and holding the threshold value.


<img src="https://cloud.githubusercontent.com/assets/16938963/13077493/beef22fc-d4c1-11e5-968e-e3f441458591.PNG" width="250">


Perform a gesture the way you recorded it.

When a gesture is recognized it is shown together with some of its parameters:

* Likelihood - indicates how certainly the algorithm thinks the gesture the algorithm suggested is really the gesture you've performed.
* Score - an indication to the 'quality' of the gesture  performed.
* Threshold - this parameter 'protects' you from false-positives. Even if the likelihood of the recognition is high, the score must be higher than the threshold to assure the recognition is not result of noise.
In some cases, the algorithm may yield another candidate gesture whose likelihood is pretty close to the gesture recognized. The other gesture will be shown as well. This could happen if you've recorded 2 or more gestures that look too similar to each other. It's up to you to decide if situations where the algorithm mixes those gestures up is favorable or not, depending on you use case.

A recognized gesture is shown for a few seconds.

#### Advanced mode
Click 'advanced' if you want to get more visibility and control when you fine-tune your solution.

The table below shows all the other gestures the algorithm currently 'suspects'. These gestures are not recognized either because their likelihood is too low or because their score is lower than their threshold.

The default threshold for each gesture is suggested by the algorithm. If you are certain you've performed a gesture and its score appears to be lower than its threshold, you may consider lowering the threshold for that gesture. Be careful as too low a threshold may lead to false-positive recognitions.

_Tip: If you are at rest and a gesture is shown with a significant score, it might be because, while recording, you either hesitated before starting the movement or waited after you finished and before you tapped the 'End' button. Consider deleting the gesture and recording it again._
