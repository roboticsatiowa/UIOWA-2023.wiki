# gui.py

`gui.py` is a Python script that subscribes to the video feeds published by the `cameras.py` script and displays them in separate OpenCV windows. The script is designed to run inside a ROS2 environment.

## Description

The script defines a `WebcamReceiver` class, which is a subclass of the `Node` class from the `rclpy` library. It initializes three subscriptions to the camera topics (`hand_camera`, `chest_camera`, and `sky_camera`) and sets up callbacks for each subscription.

In the callback methods, the script receives the `Image` messages, converts them to OpenCV images using the `CvBridge` class, and displays them in separate windows named "Camera Feed 1", "Camera Feed 2", and "Camera Feed 3".

## Requirements

There are no specific hardware or software requirements for this script, but it assumes that the video feeds are being published to the rover's ROS2 environment by the `cameras.py` script. The script also relies on OpenCV for displaying the video feeds.

## Usage

To use `gui.py` within your ROS2 environment, follow these steps:

1. Make sure your workspace is properly set up and sourced (see the main repository's setup and deployment instructions).
2. In the `package.xml` file of the package containing `gui.py`, ensure that the following dependencies are listed:
   - rclpy
   - sensor_msgs
   - cv_bridge
   - OpenCV (if not included as a dependency of cv_bridge)
3. If not already done, add an entry point for the `gui.py` script in the `setup.py` file of the package.
4. Build your workspace and source the updated environment.
5. Run the script using the `ros2 run` command, specifying the package name and the entry point for `gui.py`.

The script will start subscribing to the video feeds published by the `cameras.py` script and display them in separate OpenCV windows.
