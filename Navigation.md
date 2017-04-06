 At this point, we have created a simulated differential drive model that satisfies the necessary pre-requisites for autonomous navigation: the transform tree, odometry, laser scanner, and base controller. We are now ready to make our simulated robot move around on its own by using ROS's navigation stack. In this tutorial, we are going to:

    Plug in the ROS navigation stack
    Create a map
    Navigation with the map 


As you can see, these steps are all well documented so we are just putting it all together for our robot.

Overview: Using the ROS Navigation Stack


Goal: Integrate the ROS navigation stack for our simulated robot

Purpose: Enable autonomous navigation so we do not need to remotely control our robot

Resources

    Launch file examples using the ROS navigation stack
    Tips for organizing large projects
    Launch file examples for numerous robot projects
    roscd turtlebot_navigation/launch/includes for more launch file examples 


Repository Code

git clone -b navigation https://github.com/richardw05/mybot_ws.git


Video Walkthrough
[youtube video](https://youtu.be/HIK1KBw-Jn4)

Mapping and Navigation: Turtlebot (Optional)

Learning to make the Turtlebot move autonomously helps to establish a baseline on what kind of behavior to expect. There are basically three steps: creating the map, saving the map, and loading the map.

    Creating the Map

    Run the following commands below. Use the teleop to move the robot around to create an accurate and thorough map.

    In Terminal 1, launch the Gazebo world

    roslaunch turtlebot_gazebo turtlebot_world.launch


    In Terminal 2, start map building

    roslaunch turtlebot_gazebo gmapping_demo.launch


    In Terminal 3, launch rviz and set the following parameters: Localmap/Costmap/Topic to /map Globalmap/Costmap/Topic to /map

    roslaunch turtlebot_rviz_launchers view_navigation.launch

    In Terminal 4, start teleop

    roslaunch turtlebot_teleop keyboard_teleop.launch


    Saving the Map

    In Terminal 5, save the map to some file path

    rosrun map_server map_saver -f ~/mybot_ws/test_map


    Loading the Map

    Close all previous terminals and run the following commands below. Once loaded, use rviz to set navigation waypoints and the robot should move autonomously.

    In Terminal 1, launch the Gazebo world

    roslaunch turtlebot_gazebo turtlebot_world.launch


    In Terminal 2, start map building

    roslaunch turtlebot_gazebo amcl_demo.launch map_file:=~/mybot_ws/test_map.yaml


    In Terminal 3, launch rviz

    roslaunch turtlebot_rviz_launchers view_navigation.launch


Mapping and Navigation: Our Robot

We follow the same steps for our own differential drive robot.

Note, we modified our model to navigate a bit better. For example, we added an extra caster wheel to reduce bouncing laser during abrupt stops. We understand that our robot model requires additional tweaking as it has some weird navigational kinks. Any suggestions would be appreciated. Nevertheless, our model is sufficient for playing with the ROS navigation stack.

    Creating the Map

    Run the following commands below. Use the teleop to move the robot around to create an accurate and thorough map.

    In Terminal 1, launch the Gazebo world

    roslaunch mybot_gazebo mybot_world.launch

    In Terminal 2, start map building

    roslaunch mybot_navigation gmapping_demo.launch


    In Terminal 3, launch rviz and set the following parameters:

    roslaunch mybot_description mybot_rviz_gmapping.launch


    In Terminal 4, start teleop

    roslaunch mybot_navigation mybot_teleop.launch


    Saving the Map

    In Terminal 5, save the map to some file path

    rosrun map_server map_saver -f ~/mybot_ws/src/mybot_navigation/maps/test_map


    Loading the Map

    Close all previous terminals and run the following commands below. Once loaded, use rviz to set navigation waypoints and the robot should move autonomously.

    In Terminal 1, launch the Gazebo world

    roslaunch mybot_gazebo mybot_world.launch


    In Terminal 2, start map building

    roslaunch mybot_navigation amcl_demo.launch


    In Terminal 3, launch rviz

    roslaunch mybot_description mybot_rviz_amcl.launch


Misc

    (Optional) Install Turtlebot for a good reference

    sudo apt-get install ros-kinetic-turtlebot ros-kinetic-turtlebot-apps ros-kinetic-turtlebot-

    interactions ros-kinetic-turtlebot-simulator ros-kinetic-kobuki-ftdi ros-kinetic-ar-track-

    alvar-msgs

    If ROS cannot find turtlebot_gazebo

    rosdep update

    Trouble creating a proper map?

    Consider lowering the resolution of your map. Change delta value from .05 to .01 in:

    /opt/ros/kinetic/share/turtlebot_navigation/launch/includes/gmapping.launch.xml

    Spinning a lot when moving autonomously?

    Set these parameters to dampen commands sent to the base controller. Add

    <param name="move_base/DWAPlannerROS/max_rot_vel" value="1.0"/>
    <name="move_base/DWAPlannerROS/acc_lim_theta" value="10.0"/>

    in

    /opt/ros/kinetic/share/turtlebot_gazebo/launch/amcl_demo.launch

    AMCL not loading the map properly?

    When you save the map file, the YAML file contains a path to the PGM file; therefore, you cannot move the map files around. If you do, redirect the path in the YAML file.

