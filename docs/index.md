# ME 4305: Autonomous Romi Robot

[View the project repository](YOUR_REPOSITORY_URL)

## Project and strategy

## Project Overview
The items used are Romi Chassis Kit, reflectance sensor, left and right bumper switch assemblies, IMU. The code is written for the ME4305 Fall 2026 track. The objective is to complete the track, meeting every checkpoint and with the fastest time. 

## Track Strategy
Every movement in this track can be classified as a lane change, encoder motion, in-place pivot turn, or line following. Romi will move to the next maneuver once one is completed, when the black line is found or lost, or when the bump sensor is activated.

## Theory and implementation. Explain the principles behind your design and how you turned them into working code. Describe the final task structure, state transitions, feedback loops, and algorithms that mattered. For example, trace how a steering decision becomes wheel-speed requests and how the wheel controllers act on them. Include short, well-chosen code excerpts where they help explain a technique.

## System Design
The line following sensor uses reflectance and is attached to the bottom front of Romi. Each dot on the sensor sees dark and light, and Romi is coded to follow the black and adjust the motors accordingly. The bump sensors are also from Pololu, which together consists of 6 switches. Once activated, Romi is coded to stop, for safety precautions and testing, except in the garage when Romi is meant to interact with the wall. Having this many switches ensures that at least one will be pressed, even when alignment with the wall is not ideal. The motors came with the kit and are responsible for all of Romi's movements.

## Code Structure

TaskTrack controls the order of operations, so that Romi can complete the track successfully. If the track were different, the order of states and motions in TaskTrack would change. It is responsible for planning all motion, including initializing the lane change, enabling line following, setting encoder motion distances, and setting in-place pivot angles. States and substates continue when end conditions are met, and the TaskTrack is meant to run through once per run on the track. TaskLine is called when line following is required, such as the beginning of the lane change or during the slalom. Once the end condition is met, control will be given back to TaskTrack for the next step. TaskIMU does all the motions requiring heading, including the lane change, in-place pivot turns, and completing the loop. Encoder motion is also in TaskIMU, even though it does not require heading, so a better name would probably be TaskMotion. TaskMotor controls the motor speeds and includes PI control for accurate speed. "main" is the highest level, and enables TaskTrack to start.

Wheels receive speed requests, and the motor controller compares the requested speed to its measured speed. Speeds are measured by the encoders. The controller uses the error to adjust the motor command until the setpoint is reached. For encoder motion, an equal speed is set for both wheels. In-place pivots have an equal but opposite speed set for the wheels. Line following requests a higher setpoint on the side that sees more white, and a lower setpoint on the side that sees more black, with the centroid aiming to be in the middle.

## Diagrams and evidence. Reuse and update useful figures from the labs and TP 0x01 so they match the code in your repository. Task diagrams can show who does what, state-transition diagrams can show what advances a maneuver, and block diagrams can show how feedback affects motor commands. Add plots or scheduler profiler snapshots where they support a specific claim, and explain what each piece of evidence shows.

## Demonstration videos. Embed or link to the official run. Include additional recorded trials that show robustness or repeatable behavior. Label each video and tell the reader what to watch for. Be clear about what Romi completed and any important limitations that remained.
