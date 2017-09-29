A nice succinct explanation of most robotics related terms.

### CAN bus / CAN
The interface that we use to communicate with the motor controllers and pneumatics. On the robot, it goes over two yellow and green wires that are twisted together.

### Drive Train
The term used for the motors and wheels that move the robot. Usually there are two sides to this, on the left and right.

### Encoder
An encoder keeps track of how many times a motor has gone around, and sends that information back to the roboRIO. It can be used to accurately drive to exact distances and at exact speeds.

### Gyro
A sensor that tells the current angle of the robot.

### Motion Magic
A way of automagically generating and using motion profiles on the Talon SRX.

### Motion Profile
A way of controlling the motion of a part taking into account time and power needed for acceleration, deceleration and cruise.
![motion profile](http://www.ni.com/cms/images/devzone/tut/a/ce36be30697.gif)

### Motor Controller/Talon
Talons or motor controllers are used to convert a weak signal that indicates the power to send to a motor into the actual power sent to the motor. Many controllers also have more advanced features, like Motion Magic :tm:.

### PID Loop/Controller
A PID loop is used to control the various mechanisms on the robot in a smoother way. It prevents overshoot (going too far past your target) and undershoot (falling short of your target). It consists of three terms, the Proportional, Integral, and Derivative. Read more on [Wikipedia](https://en.wikipedia.org/wiki/PID_controller).


### Pneumatics control module / PCM
Controls all the pneumatics on the robot by switching solenoids on and off.

### Potentiometer / Pot
A sensor that can tell the angle of some part of the robot, like an arm or turret. Unlike an encoder, it stores an absolute position. For example, 0 degrees will always be the same position even if the robot is power cycled. However, they can only rotate a limited distance.

### Raspberry Pi
A single board computer running Linux. We used one for vision processing in the 2017 season.

### roboRIO
The roboRIO is the brains of the robot. It runs the primary robot code and sends signals to the motor controller.

### Solenoid
An electronic valve that is switched on and off by the PCM to operate pneumatic cylinders on the robot.

### Vision / Computer Vision
Using a camera on the robot to track game objects.