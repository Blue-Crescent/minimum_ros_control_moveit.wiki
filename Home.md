This is my ROS study repository for ros_control + MoveIt! for RealRobot implementation.

# Prerequire
`sudo apt-get install ros-kinetic-desktop-full`

`sudo apt-get install ros-kinetic-ros-control ros-kinetic-ros-controllers`

`sudo apt-get install ros-kinetic-joint-state-publisher`# This install is not required for running trobo_control node.

`sudo apt-get install ros-kinetic-robot-state-publisher`# This install is not required for running trobo_control node.

`sudo apt-get install ros-kinetic-moveit` # This install is not required for running trobo_control node.

# Command
## Remote Robot with tiny CPU
`git clone https://github.com/Blue-Crescent/minimum_ros_control_moveit.git`

`catkinmake`

`roslaunch minimum_ros_control trobo_world.launch` 

## Host PC
`git clone https://github.com/Blue-Crescent/minimum_ros_control_moveit.git`

`catkinmake`

`roslaunch moveit_trobo demo_trobo.launch` # This launch file is running by PC with complex calculation.

## Sample

Right side console output is ssh connection to tiny CPU robot.
Moveit and Rviz are runnning by Host PC.

![rviz](wiki/screenshot/out.gif)
![rqt_graph](wiki/screenshot/graph.png)


I'm Japanese. 
Sorry for inconvenience to you if my first github commit is in your way..