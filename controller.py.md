# controller.py

`controller.py` is a Python script that subscribes to the `joy` topic, which publishes the input from an Xbox controller. The script is designed to run inside a ROS2 environment and is currently incomplete; it requires further development to interact with the rover's hardware.

## Description

The script defines an `XboxControllerNode` class, which is a subclass of the `Node` class from the `rclpy` library. It initializes a subscription to the `joy` topic and sets up a callback for handling the input from the Xbox controller.

In the callback method, the script receives the `Joy` messages, logs the button and axis values, and calls functions to perform tasks based on the button presses. Currently, there are placeholder functions for the A and B buttons, but more tasks can be added for different buttons.

## Requirements

This script assumes that the `joy` node is running and publishing the Xbox controller input to the `joy` topic. Before using this script, make sure the `joy` node is set up and functioning properly.

Please note that the script is currently incomplete and requires further development to interact with the rover's hardware.

## Usage

To use `controller.py` within your ROS2 environment, follow these steps:

1. Make sure your workspace is properly set up and sourced (see the main repository's setup and deployment instructions).
2. In the `package.xml` file of the package containing `controller.py`, ensure that the following dependencies are listed:
   - rclpy
   - sensor_msgs
3. If not already done, add an entry point for the `controller.py` script in the `setup.py` file of the package.
4. Build your workspace and source the updated environment.
5. Run the script using the `ros2 run` command, specifying the package name and the entry point for `controller.py`.

The script will start subscribing to the `joy` topic and perform tasks based on the button presses and analog stick values from the Xbox controller.

Please note that this script is currently incomplete and requires further development to interact with the rover's hardware.
