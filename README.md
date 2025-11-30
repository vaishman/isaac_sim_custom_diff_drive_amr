# Custom Differential Drive AMR for Isaac Sim

A custom-built Autonomous Mobile Robot (AMR) in NVIDIA Isaac Sim with differential drive control, 2D LiDAR, and RGB camera integration for ROS2.

## Overview

This project features a custom AMR robot built using basic mesh shapes in Isaac Sim. The robot is equipped with physics properties, a 2D LiDAR sensor, an RGB camera, and differential drive control. The robot can be controlled via keyboard (WASD keys) and publishes sensor data to ROS2 topics for visualization and further processing.

## Demo

A demonstration video is available:
[Watch Demo Video](https://drive.google.com/file/d/1liZbWaR-0CQJNf2iSAgVU-3ZvBa61qTa/view?usp=drive_link)

## Features

- **Custom Robot Design**: Built using basic mesh shapes in Isaac Sim with physics properties
- **Differential Drive Control**: Mobile base with differential drive kinematics
- **2D LiDAR Sensor**: Publishes laser scan data to ROS2 topic `scan_lidar`
- **RGB Camera**: Mounted on top of the robot for visual perception
- **Keyboard Control**: WASD key controls for robot movement
- **ROS2 Integration**: Full ROS2 topic support for sensor data
- **RViz Visualization**: Laser scan data can be visualized in RViz

## Requirements

- NVIDIA Isaac Sim (2023.1 or later recommended)
- ROS2 (Humble or later)
- RViz2 (for visualization)
- Isaac Sim ROS2 Bridge

## Setup

1. **Install Isaac Sim**
   - Download and install NVIDIA Isaac Sim from the [official website](https://developer.nvidia.com/isaac-sim)

2. **Install ROS2**
   - Follow the [ROS2 installation guide](https://docs.ros.org/en/humble/Installation.html) for your system

3. **Set up Isaac Sim ROS2 Bridge**
   - Ensure the Isaac Sim ROS2 bridge is properly configured in your Isaac Sim installation

4. **Load the USD File**
   - Open Isaac Sim
   - Load the `1_1.usd` file from this repository

## Usage

### Starting the Simulation

1. Launch Isaac Sim
2. Open the `1_1.usd` scene file
3. Ensure the ROS2 bridge is running and connected

### Controlling the Robot

Use the following keyboard controls:
- **W**: Move forward
- **S**: Move backward
- **A**: Turn left
- **D**: Turn right

### ROS2 Topics

The robot publishes the following topics:

- **`/scan_lidar`** (sensor_msgs/LaserScan): 2D LiDAR scan data

Additional topics may be available for:
- Camera image data (RGB camera)
- Robot odometry
- Joint states

### Visualization

To visualize the laser scan data in RViz:

```bash
# Terminal 1: Start RViz
rviz2

# In RViz:
# 1. Add a "LaserScan" display
# 2. Set the topic to `/scan_lidar`
# 3. Adjust the frame_id if needed
```

## Project Structure

```
custom_diff_drive_amr/
├── 1_1.usd          # Isaac Sim scene file with the custom AMR
└── README.md        # This file
```

## Notes

- The robot is built using basic mesh shapes available in Isaac Sim
- Physics properties are configured for realistic simulation
- The 2D LiDAR and RGB camera are mounted on top of the robot base
- Differential drive control allows for smooth mobile robot navigation


## Acknowledgments

Special thanks to [NVIDIA Deep Learning Institute (DLI)](https://www.nvidia.com/en-us/training/) for providing the educational resources and training that made this project possible.

