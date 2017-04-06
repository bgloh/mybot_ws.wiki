 A robot that effectively interacts with the surrounding environment needs three basic building blocks:

    sensors to reveal the surrounding environment
    planning to figure out what to do
    actuators that make the robot move


We will show how to add sensors to our basic differential drive model. Once equipped with sensors, our robot will be sufficiently equipped to use the ROS navigation stack, which will enable it to move on its own!

Overview: Simulating Sensors

Goal: Add exteroceptive sensors to our simulated differential drive robot

Purpose: Enable algorithms that depend on perceiving the surrounding environment (aka autonomous navigation!!).

References:

    Gazebo Plugin Library
    Gazebo Camera Tutorial

Repository Code

git clone -b base_sensors https://github.com/richardw05/mybot_ws.git


Video Walkthrough
[youtube video](https://youtu.be/EZ3MYf24c6Y)


Simulating a Camera

We only need to add two blocks of code.

    mybot_description/urdf/mybot.xacro - Add the camera model
    mybot_description/urdf/mybot.gazebo - Add the camera plugin


Launch the model in Gazebo.

roslaunch mybot_gazebo mybot_world.launch


Run a node to view the camera data.

rosrun image_view image_view image:=/mybot/camera1/image_raw


Insert an object in the Gazebo simulator to ensure that it shows up in the camera view.

Launch rviz.

roslaunch mybot_description mybot_rviz.launch


Ensure that camera data can be read in rviz with the topic: /mybot/camera1/image_raw

Simulating a Laser

Once again, only two-ish blocks of code:

    mybot_description/urdf/mybot.xacro - Add the laser model
    mybot_description/urdf/mybot.gazebo - Add the laser plugin
    mybot_description/meshes/hokuyo.dae (optional) - Fancy hokuyo laser model


Launch in Gazebo and rviz to check

Note: Many report that the laser scan does not detect anything. In mybot.gazebo, consider switching libgazebo_ros_gpu_laser.so to libgazebo_ros_laser.so 