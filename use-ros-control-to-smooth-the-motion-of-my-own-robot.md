Basicly, the whole logic is like this.

1. pop up the hardware interface: run gazebo for virtual simulation and run robotHW for real world execution.
2. spawn controllers using controller_manage, launch multiple controllers at once using launch file.
3. send command from top layer application like moveit or send directly from command line to move the robot in either simulation or real world.

note: the whole process has nothing to do with rviz.

## how to write controllers

in order to use ros control, the urdf file must have transmission tag to define the relationship between joint and servo motor.

1. define transmission in urdf, where you define the controller type
2. write a launch file to spawn all the controllers using controller_manager spawner.

## Problems:
1.could not find any executable in controller_manager package. I found that executable are installed under /opt/ros/kinetic/lib/controller_manager/ while rosrun find executable under/opt/ros/kinetic/share/controller_manager/. so I solved this using:

sudo cp /opt/ros/kinetic/lib/controller_manager/* /opt/ros/kinetic/share/controller_manager/

2.after running the controller_manager to load controller, it says:"Controller Spawner couldn't find the expected controller_manager ROS interface."

this is because the gazebo ros control was not installed and the gazebo can not provide controller_manager service. Refer to: [this problem](http://answers.gazebosim.org/question/12673/problem-with-start-controller-with-roslaunch-controller-spawner-couldnt-find-the-expected-controller_manager-ros-interface/)

This is solved by:

sudo apt install ros-kinetic-gazebo-ros-control

in robot urdf, it is mandatary to add gazebo-ros-control plugin so that gazebo will launch controller_manager service when spawning the robot model into gazebo.

''' html
  <gazebo>
    <plugin name="gazebo_ros_control" filename="libgazebo_ros_control.so">
      <robotNamespace>/rrbot</robotNamespace>
      <robotSimType>gazebo_ros_control/DefaultRobotHWSim</robotSimType>
    </plugin>
  </gazebo>
'''