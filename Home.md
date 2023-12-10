<div>
<img src="https://raw.githubusercontent.com/JumppanenTomi/presentation-tool-with-hand-gestures/master/src/assets/handwave-logo.svg" alt="logo" width="500"/>
<br/><br/>
<div>

1. [What Is HandWave?](https://github.com/JumppanenTomi/presentation-tool-with-hand-gestures/wiki#what-is-handwave)
2. [What Is HandWaveFor?](https://github.com/JumppanenTomi/presentation-tool-with-hand-gestures/wiki#what-is-handwave-for)
4. [What Technologies Underlie HandWave?](https://github.com/JumppanenTomi/presentation-tool-with-hand-gestures/wiki#what-technologies-underlie-handwave)
5. [How Does HandWave Accomplish Its Goals?](https://github.com/JumppanenTomi/presentation-tool-with-hand-gestures/wiki#how-does-handwave-accomplish-its-goals)
6. [Authors](https://github.com/JumppanenTomi/presentation-tool-with-hand-gestures/wiki#authors)
7. [Licenses and Issues](https://github.com/JumppanenTomi/presentation-tool-with-hand-gestures/wiki#licenses-and-issues)

## What Is HandWave?
In the rapidly evolving landscape of AI and Machine Learning, innovation is inevitable. HandWave represents a cutting-edge application that harnesses the power of hand gestures and facial recognition to enable computer control. Utilizing camera-based gesture and facial detection, HandWave simplifies computer interaction, particularly in remote presentation scenarios, serving as a versatile tool that enhances accessibility and boosts productivity.

**History of HandWave**

HandWave traces its roots back to the original idea of remote presentation control, using Hand Gesture Recognition library of Google MediaPipe. Initially developed by a team of four Metropolia students in 2023, this project has continually evolved and expanded its capabilities. Over time, it has integrated additional libraries and features, aiming to deliver both convenience and pioneering solutions for future endeavors.

## What Is HandWave For?
HandWave is designed to do the following:

- Transform hand movements into intuitive commands to navigate the computer.
- Track face landmarking to prevent unintentional keystrokes.
- Screens or applications selection to implement movements.
- Screen recording and saving to local drive.
- Supporting near real-time monitoring, recording, and operational control.


## What Technologies Underlie HandWave?
HandWave consists of:
- **Front-end**: React, TypeScript, Vite, Google Mediapipe
- **Back-end**: Electron, Sequelize, SQLite3, nut-js

## How Does HandWave Accomplish Its Goals?
HandWave operates by:
- Leveraging the HaGRID Dataset, an invaluable resource for the development of hand gesture recognition systems.
- Incorporating Google Mediapipe solutions, such as the Hand Gesture Recognizer and Face Landmarking, to effectively detect and interpret gestures and facial features.
- Implementing Typescript as the primary programming language within the project, with Vite as the module bundler.
- Using Electron.js to ensure cross-platform compatibility across various operating systems (Windows, Linux, Mac).
- Employing nut.js as a versatile source for comprehensive desktop automation, including functionalities like mouse manipulation, keyboard input, and screen recognition.
- Utilizing Sequelize and SQLite3 to manage the database and persist custom gestures with associated keystrokes.

## Authors
- Tomi Jumppanen
- Roope Laine
- Anton Tugushi
- Dat Pham

## Licenses and Issues
Tutorials and documentation for our application are accessible on this wiki website. If you encounter any missing information, please create a new issue [here](https://github.com/JumppanenTomi/presentation-tool-with-hand-gestures/issues), and our team is committed to offering a timely resolution. Your feedback is valued and helps us improve our service.