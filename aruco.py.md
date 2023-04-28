# aruco.py

`aruco.py` is a Python script that subscribes to the video feeds published by the `cameras.py` script, detects ArUco markers in the video frames, and publishes the video frames with the detected markers highlighted. The script is designed to run inside a ROS2 environment.

## Description

The script defines an `ArucoMarkerPublisher` class, which is a subclass of the `Node` class from the `rclpy` library. It initializes three subscriptions to the camera topics (`sky_camera`, `hand_camera`, and `chest_camera`) and sets up callbacks for each subscription. It also initializes three publishers for the video frames with detected ArUco markers.

In the callback methods, the script receives the `Image` messages, converts them to OpenCV images using the `CvBridge` class, detects ArUco markers in the images using the OpenCV ArUco module, and highlights the detected markers. It then converts the images with markers back to ROS2-compatible `Image` messages and publishes them to the respective topics (`sky_aruco`, `hand_aruco`, and `chest_aruco`).

## Requirements

There are no specific hardware or software requirements for this script, but it assumes that the video feeds are being published to the rover's ROS2 environment by the `cameras.py` script. The script also relies on OpenCV and its ArUco module for detecting and highlighting the markers.

## Usage

To use `aruco.py` within your ROS2 environment, follow these steps:

1. Make sure your workspace is properly set up and sourced (see the main repository's setup and deployment instructions).
2. In the `package.xml` file of the package containing `aruco.py`, ensure that the following dependencies are listed:
   - rclpy
   - sensor_msgs
   - cv_bridge
   - OpenCV (if not included as a dependency of cv_bridge)
3. If not already done, add an entry point for the `aruco.py` script in the `setup.py` file of the package.
4. Build your workspace and source the updated environment.
5. Run the script using the `ros2 run` command, specifying the package name and the entry point for `aruco.py`.

The script will start subscribing to the video feeds published by the `cameras.py` script, detect ArUco markers in the video frames, and publish the video frames with the detected markers highlighted.
