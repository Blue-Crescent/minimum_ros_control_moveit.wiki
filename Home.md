This is my ROS study repository for ros_control + MoveIt! for RealRobot implementation.

# Prerequire
`sudo apt-get install ros-kinetic-desktop-full`

`sudo apt-get install ros-kinetic-ros-control ros-kinetic-ros-controllers`

`sudo apt-get install ros-kinetic-joint-state-publisher`# This install is not required for running trobo_control node.

`sudo apt-get install ros-kinetic-robot-state-publisher`# This install is not required for running trobo_control node.

`sudo apt-get install ros-kinetic-moveit` # This install is not required for running trobo_control node.

# Command
## Host PC
`git clone https://github.com/Blue-Crescent/minimum_ros_control_moveit.git`

`catkin_make`

`export ROS_IP=192.168.179.9`

`roscore`

`roslaunch moveit_trobo demo_trobo.launch` 


## Remote Robot with tiny CPU
`git clone https://github.com/Blue-Crescent/minimum_ros_control_moveit.git`

`catkin_make`

`export ROS_IP=192.168.179.27`

`export ROS_MASTER_URI=http://192.168.179.9:11311/`

`roslaunch minimum_ros_control trobo_world.launch` 

## Sample

Console No.1 is runnning on tiny CPU robot (virtually). 
Moveit and Rviz are runnning by Host PC (Console No.0, No.2).

![rviz](wiki/screenshot/out.gif)
![rqt_graph](wiki/screenshot/rosgraph.png)

## Planning and Excecution sample
`rosrun moveit_trobo_commander command.py`

`rosrun moveit_trobo_commander command2.py`

I'm Japanese. 
Sorry for inconvenience to you if my first github commit is in your way..