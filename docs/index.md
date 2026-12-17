# ME 4305: Autonomous Romi Robot

[View the project repository](YOUR_REPOSITORY_URL)

## Project Overview
The items used are Romi Chassis Kit, reflectance sensor, left and right bumper switch assemblies, IMU. The code is written for the ME4305 Fall 2026 track. The objective is to complete the track, meeting every checkpoint and with the fastest time. 

## Track Strategy
Every movement in this track can be classified as a lane change, encoder motion, in-place pivot turn, or line following. Romi will move to the next maneuver once one is completed, when the black line is found or lost, or when the bump sensor is activated.

## System Design
The line following sensor uses reflectance and is attached to the bottom front of Romi. Each dot on the sensor sees dark and light, and Romi is coded to follow the black and adjust the motors accordingly. The bump sensors are also from Pololu, which together consists of 6 switches. Once activated, Romi is coded to stop, for safety precautions and testing, except in the garage when Romi is meant to interact with the wall. Having this many switches ensures that at least one will be pressed, even when alignment with the wall is not ideal. The motors came with the kit and are responsible for all of Romi's movements.

## Code Structure

Explain the main tasks and how they work together. For example,
describe which task coordinates the track and which tasks handle
line following, maneuvers, and motor control.

TaskTrack controls the order of operations, so that Romi can complete the track successfully. If the track were different, the order of states and motions in TaskTrack would change. It is responsible for planning all motion, including initializing the lane change, enabling line following, setting encoder motion distances, and setting in-place pivot angles. States and substates continue when end conditions are met, and the TaskTrack is meant to run through once per run on the track. TaskLine is called when line following is required, such as the beginning of the lane change or during the slalom. Once the end condition is met, control will be given back to TaskTrack for the next step. TaskIMU does all the motions requiring heading, including the lane change, in-place pivot turns, and completing the loop. Encoder motion is also in TaskIMU, even though it does not require heading, so a better name would probably be TaskMotion. TaskMotor controls the motor speeds and includes PI control for accurate speed.

## Feedback and Control


## Challenges and Design Decisions

Describe challenges that help explain a final design choice or
a limitation that remained. Explain what your team changed and why.

## Results and Demonstrations

Describe what Romi accomplished and any important limitations.
Add the official run and other trials, with a note about what to
watch for in each video.
