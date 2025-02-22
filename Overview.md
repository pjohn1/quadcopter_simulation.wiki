# quadcopter_simulation v2.0
Physics &amp; controls simulation of a quadcopter built from scratch using ROS2, RVIZ, and some 3d modeling from an iPhone camera

# New updates

- Added path planning using A* algorithm with a KDTree implementation
- New map and fixed up the control algorithms to run smoother
- A bunch of learning from failures...

# Motivation

The goal of this project is to create a sandbox environment for me to practice different topics in robotics and control theory. Additionally, I challenged myself to code all of the ROS nodes in C++ to improve my proficiency in the language as I am already very comfortable with Python.

# Use of Generative AI

There is no doubt that generative AI has become an incredible tool to aid in code generation. However, the goal of this project was for me to hone my coding skills. For the purposes of this project, generative AI was used similar to a search engine or Stack Overflow (rip :( ) would be used.

Example prompts include:

"Please help me debug this 12 page traceback that links to a single coding error where I probably just declared the variable type wrong" and "Should I call the delete operator 27 times on this object I created in the heap just in case it didn't work the first 26 times"

# Simulation Videos


Please navigate to the Videos page to see the progress of the simulation

# Control Structure

During my 16.30 (Feedback Control Systems) class at MIT, the final project was to control a DJI Tello drone. Our control variables were the velocity vectors and yaw rate. I wanted to replicate this in this project. Thus, the high-level control is centered around velocity vector input which is fed into a low-level controller that translates the velocity vectors into individual motor forces to control roll, pitch, and vertical acceleration. I found this approach to be much more intuitive as the velocity control can then just be based on the pose difference between the drone and the goal pose. In flowchart form, this control looks like:

![flowchart](https://github.com/user-attachments/assets/72e4a0de-c771-4d85-a82d-be261a7b5fcf)

More about the controllers can be read in the controllers folder.

# Physics Simulation

The physics simulation is centered around the first principles dynamics of a quadcopter. One paper that significantly aided in understanding how quadcopters function and how we can model the dynamics is linked here:

https://www.roboticsbook.org/S70_drone_intro.html

More information on how the physics were implemented can be found in the sim folder.

# Next Steps

I plan for this project to be an ongoing project that I can use to learn new controls skills. Currently, the next steps are:

- Create an occupancy grid based on the 3D map model for path planning
- Add sensors and control based on sensor fusion rather than raw pose extraction
- Implement different control algorithms such as LQG and experiment with MPC
