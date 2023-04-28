# cameras.py

`cameras.py` is a Python script that publishes the video feeds from three webcams connected to the rover. The feeds can then be subscribed to by other nodes in the rover's ROS2 environment.

## Description

The script defines a `WebcamStreamer` class, which is a subclass of the `Node` class from the `rclpy` library. It initializes three publishers for three different cameras (hand, chest, and sky) and sets up a timer to publish the video frames at approximately 30 FPS.

In the `timer_callback` method, the script captures the frames from each camera, converts them to ROS2-compatible `Image` messages using the `CvBridge` class, and publishes them to the respective topics.

## Requirements

There are no specific hardware or software requirements for this script, but it assumes that the cameras are connected to the rover and accessible through OpenCV. The script is designed to run inside a ROS2 environment.

## Usage

To use `cameras.py` within your ROS2 environment, follow these steps:

1. Make sure your workspace is properly set up and sourced (see the main repository's setup and deployment instructions).
2. In the `package.xml` file of the package containing `cameras.py`, ensure that the following dependencies are listed:
   - rclpy
   - sensor_msgs
   - cv_bridge
   - OpenCV (if not included as a dependency of cv_bridge)
3. If not already done, add an entry point for the `cameras.py` script in the `setup.py` file of the package.
4. Build your workspace and source the updated environment.
5. Run the script using the `ros2 run` command, specifying the package name and the entry point for `cameras.py`.

The script will start publishing the video feeds from the connected webcams to the corresponding topics (`hand_camera`, `chest_camera`, and `sky_camera`). Other nodes within the ROS2 environment can then subscribe to these topics to receive the video feeds.
