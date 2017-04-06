 We take our first steps in running ROS on an actual robot. We will transform linear and rotational target velocity commands into motor commands that will be executed by our differential drive robot's left and right wheels. We use an open loop control system that does not use sensor data (like encoders) as feedback.

Overview: Open-loop Control of a Robot

Goal: Open-loop control of a robot over WiFi via velocity commands

Purpose: Learning open-loop control of a differential drive robot, using ROS's message passing interface over WiFi, and motor control of a physical robot.

Overview:

We have two machines: a host machine running Ubuntu and a robot controlled via a Raspberry Pi. The devices communicate via ROS messages by networking them together to share the same ROS master. ROS nodes for the Raspberry Pi control the motor (left + right) and publish the robot's encoder readings. ROS nodes for the host machine compute velocity targets for the motors and also update the robot's odometry.

Outline:

    Setup software for the robot's Raspberry Pi
    Setup networking between the host machine and Raspberry Pi
    Create ROS nodes for sending motor commands to the robot
    Test that the robot correctly follows control commands


Repository Code

git clone -b openloop https://github.com/richardw05/gopigo_ws.git



Video Walkthrough

Compatability:
Software

    ROS: Kinetic
    OS: Ubuntu 16.04

Hardware

    Differential Drive Robot: GoPiGo
    WiFi USB Stick: Raspberry Pi USB WiFi Dongle


Other differential drive robots will work but may require modifying code to control the motors.

If ordering a new USB WiFi dongle, consider a WiFi device that supports 802.11 ac if you eventually intend to stream camera data in the future.

0. (GoPiGo) Software Setup

The robot's Raspberry Pi will interface with the GoPiGo board that controls and communicates with various peripherals (like motors, IR sensors, etc.). We will install ROS and the GoPiGo library on the Raspberry Pi.

    Install ROS on the Raspberry PiThe Raspberry Pi uses a custom ROS installation procedure. Please follow the tutorial here: wiki.ros.org/ROSberryPi/Installing ROS Kinetic on the Raspberry Pi.
    Install GoPiGo on the Raspberry Pi Instructions for installing the GoPiGo library can be found here: http://www.dexterindustries.com/GoPiGo/programming/python-programming-for-the-raspberry-pi-gopigo/installing-gopigo-python-library


1. (Optional) Networking with ROS over WiFi

WiFi networking will allow the host machine and robot to communicate via ROS messages. We first setup the WiFi network and then configure the ROS network.

    WiFi Networking Setup.

    If you can already SSH between machines, you can skip this.Make sure that both devices are connected to the same subnet (or simply connected to the same router). We will want to SSH from the host machine to the Raspberry Pi.

    If you do not know the device's IP address, use nmap to search for devices on the subnet.

    nmap -sn 192.168.1.0/24


    You should now be able to SSH into the Raspberry Pi.

    ssh pi@{IPADDRESS}


    If you have trouble SSH'ing into the Raspberry Pi, you may need to add your host's SSH public key into the Raspberry Pi's ~/.ssh/authorized_keys.

    As an optional step, IP address are difficult to remember and change periodically so consider using hostname instead

    hostname -I


    ROS Over WiFi

    We setup both devices to communicate over WiFi with ROS by making them share the same ROS master. We choose to run the ROS master on the host machine.On the host machine, start ROS master

    roscore


    On the Raspberry Pi, configure it to use the host machine's ROS master.

    For a temporary solution,

    export ROS_MASTER_URI=http://IP_ADDRESS:11311


    For a permanent solution, add the line above to your .bashrc file.

    Test that this works. On the Raspberry Pi:

    rostopic pub /test std_msgs/Float32 5.0


    On the host machine:

    rostopic echo /test


Resources:

    wiki.ros.org/ROS/Tutorials/MultipleMachines
    nootrix.com/software/ros-networking
    wiki.ros.org/turtlebot/Tutorials/indigo/NetworkConfiguration


2. Architecture

In this project, our host machine will read in high level target velocity commands for the robot's body that is translates into individual left and right wheel commands for the robot to execute. As illustrated below, we have two key ROS nodes: diffdrive_controller which is run on the host machine and gopigo_controller which is run on the robot. This separation will allow us to substitute other robot hardware in the future by re-writing the GoPiGo specific ROS nodes.

Given some target velocity for the robot body, we transform it into individual left and right wheel motor commands
Given some target velocity for the robot body, we transform it into individual left and right wheel motor commands

Borrowing from the architecture of the ROS navigation stack, we are basically implementing the base controller. Shown below is a more fine-grain break down of the core messages transmitted between ROS nodes.

Flow of ROS messages across ROS nodes.
Flow of ROS messages across ROS nodes.

Operationally, we take target linear and rotational velocities and use inverse kinematics to generate tangential wheel velocities for the left and right wheel. The robot transforms these tangential velocity targets into angular velocity targets. These are then transformed into motor command and send to the motors. Details are further discussed in the implementation below.

Given target linear and rotational velocities for the robot body, we compute corresponding angular velocities for the left and right wheels and then compute the corresponding motor commands.
Given target linear and rotational velocities for the robot body, we compute corresponding angular velocities for the left and right wheels and then compute the corresponding motor commands.

3. Implementation

We implement this project from the ground up. We start by initializing the work space. We then create the GoPiGo controller that interfaces with the motors. On top of this, we build the differential drive controller that will control velocity targets for each wheel.

    Initialize a New Workspace

    We create a workspace called gopigo_ws. Recall the catkin commands:

    mkdir gopigo_ws
    catkin init
    cd gopigo_ws
    mkdir src
    catkin build


    GoPiGo Controller

    The GoPiGo controller receives target velocities and transforms them into motor commands for the robot to execute. For each wheel, we take the target tangential velocity (how fast to move forwards or backwards), transform it into an angular velocity (how fast to spin the wheel), and then transform it into motor commands (direction and speed of the motor).

    Define the following:
        v: tangential velocity
        w: angular velocity
        R: wheel radius
     

    To relate tangential velocity with angular velocity,

    For the motors, we can specify motor direction (0 backwards; 1 forwards) and motor speed (0 slowest; 255 fastest). Given that motor speeds are unitless, we will create a mapping from target angular velocities to motor commands.

    A few factors to consider: there is a minimum motor command speed below which the wheels simply do not move, there is a maximum motor command speed above which we cannot increase further, and we must discretely specify the direction in which the motor spins.

    Mapping angular velocity wheel targets (rad/s) to motor commands (0, 255)
    Mapping angular velocity wheel targets (rad/s) to motor commands (0, 255)

    As depicted above, we create a simple piecewise linear mapping from angular velocities to motor command as depicted below. We interpolate the angular velocity when given minimum and maximum motor speeds. Further calibration could help create a more fine-grain mapping in the future.

    Resources:
        To understand the equations: http://www8.cs.umu.se/kurser/5DV122/HT13/material/Hellstrom-ForwardKinematics.pdf
     
    Differential Drive Controller

    The differential drive controller takes /cmd_vel messages and computes tangential velocities for left and right wheels. It is not entirely obvious how we go from linear and rotational velocities (v, w) for the robot's body to individual wheel velocities. Fortunately, this is a well-studied problem known as inverse kinematics.

    Define the following inputs:
        : target linear velocity of the robot body
        : target rotational velocity of the robot body
        L: distance between robot wheels
     

    Define the following outputs:
        : tangential velocity of right wheel
        : tangential velocity of left wheel
     

    We know the following equations hold (please see resources below for further explanations). The basic intuition is that the top equation reflects the situation when the robot is moving straight forward while the bottom equation reflects the robot rotating in place:

     

    Interestingly, we can solve these equations to get:

     

    I encourage you to try and solve for the wheel velocities. The results make sense if you consider the edge case. Consider if we just want the robot to move straight forward so and . You will unsurprisingly get identical tangential wheel velocities causing the robot to move straight:


    Consider if we only set angular rotation so and . You will also unsurprisingly get opposite tangential wheel velocities causing the robot to rotate in place.

    Resources:
        Forward Kinematics Presentation: MotionAndSensing.pptx
        Forward Kinematics Math: http://www8.cs.umu.se/kurser/5DV122/HT13/material/Hellstrom-ForwardKinematics.pdf
        Full Robot Implementation Tutorial: http://apprize.info/programming/ros/10.html
        Base Controller Example: http://wiki.ros.org/pr2_controllers/Tutorials/Using the robot base controllers to drive the robot
        Turtlebot Control Code Examples: https://github.com/markwsilliman/turtlebot
        Differential Drive Kinematics: https://chess.eecs.berkeley.edu/eecs149/documentation/differentialDrive.pdf
        Differential Drive with Caster: http://robotics.stackexchange.com/questions/8911/how-to-find-kinematics-of-differential-drive-caster-robot
        Excellent Chapter on Kinematics: http://www.cs.cmu.edu/~rasc/Download/AMRobots3.pdf
     

    With gopigo_controller and diffdrive_controller, we now have open-loop control of the robot. By publishing /cmd_vel messages, we will be able to control the robot's movements.

4. Launcher

We introduce two ROS nodes that host several convenient launch files: nav_behaviors and gopigo_description. To launch our open loop control of an actual robot, on the host machine:

roslaunch nav_behaviors nav_behaviors.launch


On the Raspberry Pi:

roslaunch gopigo_description gopigo_interface.launch


Now that our ROS nodes are listening for velocity commands, run one of these two shell scripts in ~/gopigo_ws/:

./nav_forward.py
./nav_rotate.py


The result should be either the robot moves forward or rotates in place, respectively. If this happens, you have successfully created an open loop controller for your robot!

If you do not have access to a GoPiGo robot, you can still test the code:

Different Hardware

If you have a different type of robot, then you will need to edit gopigo_controller/src/gopigo_controller.py. Search for the gopigo_on flag and edit to transmit commands for your motors. You may need to edit the parameter values in gopigo_description/launch/gopigo_interface.launch

No Hardware

You can still test the controller in simulation. Go to gopigo_description/launch/gopigo_interface.launch and set the gopigo_on flag to False. This will eliminate any commands sent to the motors. You can then check that the following ROS messages make sense:

rostopic echo /cmd_vel
rostopic echo /lwheel_tangent_vel_target
rostopic echo /rwheel_tangent_vel_target
rostopic echo /lwheel_angular_vel_control
rostopic echo /rwheel_angular_vel_control
rostopic echo /lwheel_angular_vel_motor
rostopic echo /rwheel_angular_vel_motor


If you execute nav_forward.py, then expect to see matching values for corresponding wheels.

If you execute nav_rotate.py, then expect to see opposite values for corresponding wheels.
