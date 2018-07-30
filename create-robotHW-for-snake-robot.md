the robotHW need implement 2 things. robotHW does exactly the same thing as [gazebo_ros_control_plugin](https://github.com/ros-simulation/gazebo_ros_pkgs/blob/kinetic-devel/gazebo_ros_control/include/gazebo_ros_control/gazebo_ros_control_plugin.h), whose function is explained in gazebo [ros control tutorial](http://gazebosim.org/tutorials/?tut=ros_control).

1. implement read() and write() on the real robot
2. load controller_manager
3. (may need) connect controller to robotHW so that controllers could use read() and write() to calculate output for robot in the next timestamp