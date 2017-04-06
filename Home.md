Directory Structure

Most the tutorials converged on the following workspace structure:

    mybot_ws
        src
            mybot_control
                config
                    mybot_control.yaml
                launch
                    mybot_control.launch
                CMakeLists.txt
                package.xml
            mybot_description
                launch
                    mybot_rviz.launch
                urdf
                    macros.xacro
                    materials.xacro
                    mybot.gazebo
                    mybot.xacro
                CMakeLists.txt
                package.xml
            mybot_gazebo
                launch
                    mybot_world.launch
                worlds
                    mybot.world
                CMakeLists.txt
                package.xml


Brief explanation:

    mybot_description specifies the entire robot structure as links and joints and can launch the model in rviz.
    mybot_gazebo launches the model in the gazebo environment and contains different simulation worlds.
    mybot_control (not used) enable control over joints of our model so that it can move around.


To learn more about creating a workspace/package, check out this tutorial on YouTube.

To create the basic skeleton of the directory structure, we begin with a workspace {WORKSPACE}_ws, where we set {WORKSPACE}=mybot.

cd ~
mkdir mybot_ws
cd mybot_ws
catkin init
mkdir src
catkin build
echo "source ~/mybot_ws/devel/setup.bash" >> ~/.bashrc # Adds workspace to search path


In the src folder are three main packages, {MODEL}_control, {MODEL}_description, {MODEL}_gazebo. We set {MODEL} = mybot. To create a package: catkin_create_pkg {PKG_NAME} {PKG_DEPENDENCIES}. In this case, we have no {PKG_DEPENDENCIES} = "".

cd ~/mybot_ws/src/
catkin_create_pkg mybot_control
catkin_create_pkg mybot_description
catkin_create_pkg mybot_gazebo


Create the Robot Model (URDF)

In ~/mybot_ws/src/mybot_description/urdf, there are four files:

    mybot.xacro: primary file that loads the other three files and contains only URDF items like joints and links
    mybot.gazebo: contains gazebo-specific labels that are wrapped within gaz
    materials.xacro: maps strings to colors
    macros.xacro: macros to help simplify


Run the Models

Load the Gazebo simulator and rviz in separate terminals

roslaunch mybot_gazebo mybot_world.launch
roslaunch mybot_description mybot_rviz.launch


Send a base controller command and ensure that the robot moves in both Gazebo and rviz

rostopic pub /cmd_vel geometry_msgs/Twist "linear:
  x: 0.2
  y: 0.0
  z: 0.0
angular:
  x: 0.0
  y: 0.0
  z: 0.1"


Misc

    If the Gazebo plugin cannot be found, install the ros kinetic controllers

    sudo apt-get install ros-kinetic-ros-control
    sudo apt-get install ros-kinetic-ros-controllers
    sudo apt-get install ros-kinetic-gazebo-msgs
    sudo apt-get install ros-kinetic-gazebo-ros

    If robot is not moving in rviz, check the tf transformation tree

        rosrun tf view_frames
        evince frames.pdf
