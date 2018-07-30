in order to use ros control, the urdf file must have transmission tag to define the relationship between joint and servo motor.

could not find any executable in controller_manager package. I found that executable are installed under /opt/ros/kinetic/lib/controller_manager/ while rosrun find executable under/opt/ros/kinetic/share/controller_manager/. so I solved this using:

sudo cp /opt/ros/kinetic/lib/controller_manager/* /opt/ros/kinetic/share/controller_manager/

after running the controller_manager to load controller, it says:"Controller Spawner couldn't find the expected controller_manager ROS interface."

this is because the gazebo ros control was not installed and the gazebo can not provide controller_manager service.

This is solved by:

sudo apt install ros-kinetic-gazebo-ros-control