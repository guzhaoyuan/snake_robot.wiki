let's review the whole process of ros control.

when everything start to working properly. A control loop would include the following behavior.

- main(robotHW) read() using cpp API, changing some data in register.
- stateHandler get notified, invoking transmission to transform state to actuator, and write data in register too.
- ros controller get notified, it use the history data(really?) & current actuator position & goal 