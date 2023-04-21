# Overview
The codebase for the University of Iowa Robotics club is designed to control a rover that the club builds each year. The primary goal of the code is to enable the rover to complete various tasks and challenges at the Canadian International Rover Competition (CIRC). The code is written in Python and uses ROS2 Humble to run the code.

# Installation
Before running the code, you will need to ensure that you have the necessary dependencies installed. These include:

ROS2 Humble: ROS2 is a software framework for robot software development. ROS2 Humble is the specific version used by the University of Iowa Robotics club's codebase. You can install ROS2 Humble by following the instructions on the official ROS2 website: https://docs.ros.org/en/humble/Installation.html

Python: Python is a high-level programming language that is commonly used in robotics. You can download Python from the official Python website: https://www.python.org/downloads/

Once you have installed ROS2 Humble and Python, you can clone the repository using the following command:

`git clone https://github.com/roboticsatiowa/UIOWA-2023.git`

# Usage
To use the code, you will need to have a basic understanding of ROS2 and how it works. ROS2 is a complex software framework that is used to develop and run robot software. If you are new to ROS2, it is recommended that you start with the ROS2 tutorials on the official ROS2 website: https://docs.ros.org/en/humble/Tutorials.html

Once you have a basic understanding of ROS2, you can start running the University of Iowa Robotics club's codebase by following these steps:

Open a terminal and navigate to the directory where you cloned the repository.

Build the code using the following command:

`colcon build`

This command will compile the code and generate the necessary binaries.

Source the setup file using the following command:

`source install/setup.bash`
This command sets up your environment variables to include the necessary ROS2 packages.

