##  Contents
1. [Rules](https://github.com/Netflix/Hystrix/wiki/How-it-Works#Flow)
2. [Hand LandMarking](https://github.com/Netflix/Hystrix/wiki/How-it-Works#SequenceDiagram)
3. [Processing Settings](https://github.com/Netflix/Hystrix/wiki/How-it-Works#CircuitBreaker)
4. [Select Source](https://github.com/Netflix/Hystrix/wiki/How-it-Works#Isolation)
5. [Minimize](https://github.com/Netflix/Hystrix/wiki/How-it-Works#Threads)
6. [Start Recording](https://github.com/Netflix/Hystrix/wiki/How-it-Works#RequestCollapsing)

Upon opening HandWave's main screen, it appears as follows:

<img src="https://raw.githubusercontent.com/JumppanenTomi/presentation-tool-with-hand-gestures/master/src/assets/wiki/main-screen.png" alt="main-screen"/>

## Rules
To initialize the application, start by configuring the rules. Simply select the "Rules" icon from the main screen.

A dialog will appear, displaying the available rules count. To create a new rule, click the "+" button.

You'll need to specify the action name and the trigger gesture. There are a total of 18 available triggering gestures. Refer to the image below for a demonstration:

<img src="https://raw.githubusercontent.com/JumppanenTomi/presentation-tool-with-hand-gestures/master/src/assets/gestures.jpg" alt="gestures"/>

After defining the triggering gestures, actions are required to invoke keyboard movements. There are two action types:

### Keyboard
This action type is designed for keyboard input, offering options for press or release. Choose the desired key and click the "+" button to add the action. For instance, selecting the Space keyboard is demonstrated below:

<img src="https://raw.githubusercontent.com/JumppanenTomi/presentation-tool-with-hand-gestures/master/src/assets/wiki/rules-1.png" alt="rules-1"/>

### Delay
In multi-action rules, the delay action is used to prevent confusion or overlap between actions. See the example below:

<img src="https://raw.githubusercontent.com/JumppanenTomi/presentation-tool-with-hand-gestures/master/src/assets/wiki/rules-2.png" alt="rules-2"/>

Once configured, click "Save changes" to store the data in the database.

## Hand Landmarking
Hand landmarking enables mouse control without prior setup. Use the "L" handsign in front of the camera, as illustrated below, to control and click your mouse:

<img src="https://raw.githubusercontent.com/JumppanenTomi/presentation-tool-with-hand-gestures/master/src/assets/wiki/l-hand-sign.jpg" alt="l-hand-sign" width="200"/>

For left-clicking, pull your thumbs fowards.

## Processing Settings
### Use camera overlay
[To be filled]
### Face detection settings
This feature prevents unintended keystrokes and mouse movements by recognizing the person's face. Only the recognized person can execute gestures and remotely command the computer.

## Select Source
Choose your display source for recording, whether applications, screens, or others:

<img src="https://raw.githubusercontent.com/JumppanenTomi/presentation-tool-with-hand-gestures/master/src/assets/wiki/select-source.png" alt="select-source"/>

Once selected, the chosen screen appears on the right side of the application's main screen.

## Minimize
Minimize the application to a small taskbar to access other applications while HandWave operates in the background.

## Start recording
After setup completion, commence recording of the selected screen. This proves beneficial for specific situations such as presentations.

