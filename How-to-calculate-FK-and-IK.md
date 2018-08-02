I find that moveit provide kinematics calculation already. if you launch moveit demo by demo.launch, it will start services called /compute_fk and /compute_ik. It is super convenient to use these services than using third party libs.

Basicly, what we need to do is just setup our robot using moveit's setup_assistant. load urdf file into setup_assistant and with simple setup, it will automatically create a package with move_group in it. use the generated demo.launch file, it is simple to launch move_group and start all the service that moveit provides.

then we just need to pack our service call and ask the move_group service to compute fk and ik these for us.

In this repo, I make the snake end to move in circle, which require IK calculation for each point in the circle. I made a demo about how to call the service and then publish the result to /joint_states to move the robot in rviz. To drive the real robot, also need to publish the IK result to topic that ros controller listen to, which is implemented in circle_TwoJointPublisher.cpp