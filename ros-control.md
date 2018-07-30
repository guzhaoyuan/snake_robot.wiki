in order to use ros control, the urdf file must have transmission tag to define the relationship between joint and servo motor.

could not find any executable in controller_manager package. I found that executable are installed under /opt/ros/kinetic/lib/controller_manager/ while rosrun find executable under/opt/ros/kinetic/share/controller_manager/. so I solved this using:

sudo cp /opt/ros/kinetic/lib/controller_manager/* /opt/ros/kinetic/share/controller_manager/