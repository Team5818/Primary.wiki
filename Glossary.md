A nice succinct explanation of most robotics related terms.

### Drive Train
The term used for the motors and wheels that move the robot. Usually there are two sides to this, on the left and right.

### Encoder
An encoder keeps track of how many times a motor has gone around, and sends that information back to the roboRIO. It can be used to accurately drive to exact distances and at exact speeds.

### Motor Controller/Talon
Talons or motor controllers are used to convert a weak signal that indicates the power to send to a motor into the actual power sent to the motor. Many controllers also have more advanced features, like Motion Magic :tm:.

### PID Loop/Controller
A PID loop is used to control the various mechanisms on the robot in a smoother way. It prevents overshoot (going too far past your target) and undershoot (falling short of your target). It consists of three terms, the Proportional, Integral, and Derivative. Read more on [Wikipedia](https://en.wikipedia.org/wiki/PID_controller).

### roboRIO
The roboRIO is the brains of the robot. It runs the primary robot code and sends signals to the motor controller.

### Motion Profile
A way of controlling the motion of a part taking into account time and power needed for acceleration, deceleration and
cruise.
![motion profile](http://www.ni.com/cms/images/devzone/tut/a/ce36be30697.gif) 

### Motion Magic
A way of automagically generating and using motion profiles on the Talon SRX.

### Vision / Computer Vision
Using a camera on the robot to track game objects.

### Gyro
A sensor that tells the current angle of the robot.