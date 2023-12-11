##  Contents
1. [Rules](https://github.com/JumppanenTomi/presentation-tool-with-hand-gestures/wiki/How-it-Works#rules)
2. [Hand LandMarking](https://github.com/JumppanenTomi/presentation-tool-with-hand-gestures/wiki/How-it-Works#hand-landmarking)
3. [Processing Settings](https://github.com/JumppanenTomi/presentation-tool-with-hand-gestures/wiki/How-it-Works#processing-settings)
4. [Select Source](https://github.com/JumppanenTomi/presentation-tool-with-hand-gestures/wiki/How-it-Works#select-source)
5. [Minimize](https://github.com/JumppanenTomi/presentation-tool-with-hand-gestures/wiki/How-it-Works#minimize)
6. [Start Recording](https://github.com/JumppanenTomi/presentation-tool-with-hand-gestures/wiki/How-it-Works#start-recording)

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
Hand landmarking enables mouse control without prior setup. Use the "L" handsign in front of the camera, as illustrated below, to control and move the mouse:

<img src="https://raw.githubusercontent.com/JumppanenTomi/presentation-tool-with-hand-gestures/master/src/assets/wiki/l-hand-sign.jpg" alt="l-hand-sign" width="200"/>

For left-clicking, bring your thumb to the middle of the hand.

## Processing Settings
### Use camera overlay
This functionality does precisely what its name suggests. It generates a mesh on your face upon detection and overlays a skeleton on your hands. Primarily intended for aiding users in troubleshooting application issues, it also serves as a display corresponding to reactions/icons that overlays on the user's camera feed. This enhances visibility and transparency when demonstrating gestures, thereby improving user experience beyond debugging purposes.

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

