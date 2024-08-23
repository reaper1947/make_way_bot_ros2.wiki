# Make Way Bot ROS2

This repository provides the setup and configuration for the Make Way Bot using ROS2 Humble. It includes instructions for both simulation in Gazebo and deployment on a real robot. 

## Prerequisites

- Ubuntu 22.04 (Jammy)
- ROS 2 Humble

## Software
- Python & C++
- arduino IDE
- VSCode
## Hardware
- Raspberry Pi 4B
- Rplidar C1
- Battery 12v 3000mhA
- Arduino Uno R3/Nano
- Motor 12v with Encoder
- Motor drive L298N
- Toggle switch 
- IMU MPU6050
- USB Camera Razer KIYO
- JoyStick Logitech gamepad F310


## Installation

### Install ROS 2 Humble

1. Clone the repository:
    ```bash
    git clone https://github.com/linorobot/ros2me.git
    ```

2. Open a terminal and run the installation script:
    ```bash
    ./install
    ```

### Development Machine Setup

1. Create and set up the workspace:
    ```bash
    mkdir -p ~/dev_ws/src
    cd ~/dev_ws/src
    ```

2. Clone the `make_way_bot_ros2` repository:
    ```bash
    git clone --depth 1 --branch DEV-Machine https://github.com/reaper1947/make_way_bot_ros2.git .
    ```

3. Build the workspace:
    ```bash
    cd ~/dev_ws
    colcon build
    ```

### Robot Machine Setup

1. Create and set up the workspace:
    ```bash
    mkdir -p ~/robot_ws/src
    cd ~/robot_ws/src
    ```

2. Clone the required repositories:
    ```bash
    git clone --depth 1 --branch ROBOT-Machine https://github.com/reaper1947/make_way_bot_ros2.git .
    git clone https://github.com/reaper1947/ros_arduino_bridge.git
    git clone https://github.com/Slamtec/sllidar_ros2.git
    ```

3. Build the workspace:
    ```bash
    cd ~/robot_ws
    colcon build
    ```

## Using the Robot in Simulation (Gazebo)

### On Development Machine

1. Launch the simulation:
    ```bash
    ros2 launch nbt_bot launch_sim.launch.py world:=./src/nbt_bot/worlds/test1.world
    ```

2. Launch RViz2 for visualization:
    ```bash
    rviz2 -d src/nbt_bot/config/map.rviz
    ```

## Using the Robot in Real

### Network Configuration

Ensure that ROS2 is properly connected on the network. Test the sub-pub on topics.

### On Robot Machine

1. SSH into the robot machine from the development machine:
    ```bash
    ssh robot@192.168.1.xx
    ```

2. Run the following commands on the robot machine in separate terminals:

    - **Terminal 1: Start the robot:**
        ```bash
        ros2 launch nbt_bot launch_robot.launch.py
        ```

    - **Terminal 2: Start the LIDAR:**
        ```bash
        ros2 run rplidar_ros rplidar_composition --ros-args -p serial_port:=/dev/ttyUSB0 -p serial_baudrate:=460800 -p frame_id:=laser_frame -p angle_compensate:=true -p scan_mode:=Standard
        ```

    - **Terminal 3: Start the camera:**
        ```bash
        ros2 launch nbt_bot camera.launch.py
        ```

### On Development Machine

1. Start SLAM mapping:
    ```bash
    ros2 launch slam_toolbox online_async_launch.py slam_params_file:=./src/nbt_bot/config/mapper_params_online_async.yaml use_sim_time:=false
    ```
   if you use ROS FOXY  
    ```bash
    ros2 launch slam_toolbox online_async_launch.py params_file:=./src/nbt_bot/config/mapper_params_online_async.yaml use_sim_time:=false
    ```


2. Launch RViz2 to monitor and command:
    ```bash
    rviz2 -d src/nbt_bot/config/all.rviz
    ```

3. Control the robot with a joystick:
    ```bash
    ros2 launch nbt_bot joystick.launch.py
    ```

4. Control the robot with a keyboard:
    ```bash
    ros2 run teleop_twist_keyboard teleop_twist_keyboard --ros-args -r /cmd_vel:=/diff_cont/cmd_vel_unstamped
    ```

## Navigation (Nav2)

To start navigation, open multiple terminals on the development machine and run the following commands:

- **Terminal 1: Start Map Server**
    ```bash
    ros2 run nav2_map_server map_server --ros-args -p yaml_filename:=test.yaml -p use_sim_time:=false
    ```

- **Terminal 2: Start Lifecycle Manager**
    ```bash
    ros2 run nav2_util lifecycle_bringup map_server
    ```

- **Terminal 3: Start Localization**
    ```bash
    ros2 launch nav2_bringup localization_launch.py map:=./test.yaml use_sim_time:=false
    ```

- **Terminal 4: Start Navigation**
    ```bash
    ros2 launch nav2_bringup navigation_launch.py use_sim_time:=false
    ```

## Robot Web Server (Foxglove)

### On Robot Machine

1. Run the web video server:
    ```bash
    ros2 run web_video_server web_video_server
    ```

2. Launch the camera and robot:
    ```bash
    ros2 launch nbt_bot camera.launch.py
    ros2 run usb_cam usb_cam_node_exe --ros-args --params-file /home/nbt/robot_ws/src/usb_cam/config/params_1.yaml
    ros2 launch nbt_bot launch_robot.launch.py
    ```

### On Development Machine

1. Launch joystick control:
    ```bash
    ros2 launch nbt_bot joystick.launch.py
    ```

2. Start the ROS bridge and API:
    ```bash
    ros2 run rosbridge_server rosbridge_websocket
    ros2 run rosapi rosapi_node
    ```

3. Access the web interface:
    [Foxglove Web Interface](https://app.foxglove.dev/taweeporn-maneesin/view?ds=rosbridge-websocket&ds.url=ws%3A%2F%2Flocalhost%3A9090&layoutId=ce4e0a06-a750-41a9-8e0b-db52fffeaf78)

## License

This project is licensed under the [MIT License](LICENSE).
