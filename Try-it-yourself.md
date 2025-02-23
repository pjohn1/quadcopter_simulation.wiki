# Installation

Will update in the future with explicit instructions...

The main dependencies are ROS2-Humble and Eigen. This is ideally built in Ubuntu 22.04.

[ROS2 Installation](https://docs.ros.org/en/humble/Installation.html)

[Eigen Installation](http://eigen.tuxfamily.org/index.php?title=Main_Page#Download)

Additionally, install Gazebo:

```
sudo apt install ros-humble-gazebo-ros-pkgs
```

Depending on your system, you should be able to clone this repository and run:

```
colcon build
```

Then launch with:

```
ros2 launch quad_model view_quadcopter_launch.py
```

