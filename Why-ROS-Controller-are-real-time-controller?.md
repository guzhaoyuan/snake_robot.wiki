let's review the whole process of ros control.

## ros control work flow

when everything start to working properly. A control loop would include the following behavior.

1. main(robotHW) read() using cpp API, changing some data in register.
2. stateHandler get notified, invoking transmission to transform state to actuator, and write data in register too.
3. ros controller get notified, it use the history data(really?) & current actuator position & *occasional* command from IK(moveit) to generate command to actuator.
4. main(robotHW) write() using cpp API, changing the real position of motor.

## speed analysis

1. real() function speed mainly depend on IO speed of Dynamixel API and the respond speed of stm32 inside Dynamixel, which could be as fast as 1ms.
2. it does not take long at all, less than 0.1ms.
3. Since we do not involve the IK service in every loop, we just give the IK answer to the loop whenever there is an answer. There's only very little amount of calculation, could be super fast. less the 0.5ms.
4. write() is also a depend on IO speed, maybe 1ms or less.

so the loop rate is confined by read() and write, and both could be fast. So using ros control could achieve real-time. 

*The Core reason is that the most time consuming process - FK&IK happens occasionally and is not involved in every loop.* 

In previous projects, we wait until the command is calculated. But now, we interpolate between upper level commands with PID command to smooth the trajectory as well as increase the band width(control loop rate).
