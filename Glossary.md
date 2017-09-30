A nice succinct explanation of most robotics related terms.
----------
 
### Autonomous / Auto
The portion of the match where no external input to the robot is allowed. It must use only sensors like encoders, gyro, and camera to navigate the field. Usually 15 seconds long.

### CAN bus / CAN
The interface that we use to communicate with the motor controllers and pneumatics. On the robot, it goes over two yellow and green wires that are twisted together.
![can wire](http://www.wcproducts.net/media/catalog/product/cache/1/image/650x/040ec09b1e35df139433887a97daa66f/2/1/217-4773_1.jpg)

### Dead Reckoning
Only using encoder/gyro feedback to make the robot follow a path. Basically, not using vision in auto. Requires precise alignment and measurements to get right.

### Drive Train
The term used for the motors and wheels that move the robot. 
#### Types
* Tank: Simplest drivetrain style. One row of wheels on each side, geared together. Turns by spinning the sides opposite directions. Can have [Omni wheels](https://www.vexrobotics.com/media/catalog/product/cache/1/image/9df78eab33525d08d6e5fb8d27136e95/2/1/217-2585.jpg) to make turning easier. Pros: simple, robust, easy to control, max pushing power, fastest straight line speed. Cons: Lower maneuverability, can be pinned if caught sideways, can only use 2 sides of robot effectively for mechanisms.
* Mecanum: uses 4 independently driven [wheels](https://www.vexrobotics.com/media/catalog/product/cache/1/image/9df78eab33525d08d6e5fb8d27136e95/2/1/217-2586.jpg) with angled rollers to achieve omnidirectional motion. Pros: Maneuverable, relatively simple. Cons: hard to control, easy to push, slow, wastes power, requires 4 gearboxes instead of two.
* Swerve: Uses 4 (or 3 or n) independently rotating wheel modules for fully omnidirectional motion. Pros: ultimate maneuverability, fast, really cool. Cons: very complex and expensive, requires 8 motors, higher risk of failure.

### Encoder
An encoder keeps track of how many times a motor has gone around, and sends that information back to the roboRIO. It can be used to accurately drive to exact distances and at exact speeds.
![encoder](http://encoder.com/core/files/encoder/uploads/images/Encoder-exploded-COLOR-v2.jpg)

### Gyro
A sensor that tells the current angle of the robot.

### Motion Magic
A way of automagically generating and using motion profiles on the Talon SRX.

### Motion Profile
A way of controlling the motion of a part taking into account time and power needed for acceleration, deceleration and cruise.
![motion profile](http://www.ni.com/cms/images/devzone/tut/a/ce36be30697.gif)

### Motor Controller / Talon / CANTalon
(CAN)Talons or motor controllers are used to convert a weak signal that indicates the power to send to a motor into the actual power sent to the motor. Many controllers also have more advanced features, like Motion Magic :tm:.
![talon](https://www.vexrobotics.com/media/catalog/product/cache/1/image/9df78eab33525d08d6e5fb8d27136e95/2/1/217-8080.jpg)

### PID Loop/Controller
A PID loop is used to control the various mechanisms on the robot in a smoother way. It prevents overshoot (going too far past your target) and undershoot (falling short of your target). It consists of three terms, the Proportional, Integral, and Derivative. Read more on [Wikipedia](https://en.wikipedia.org/wiki/PID_controller).
![pid](https://upload.wikimedia.org/wikipedia/commons/thumb/4/43/PID_en.svg/971px-PID_en.svg.png)

### Pneumatics control module / PCM
Controls all the pneumatics on the robot by switching solenoids on and off.
![pcm](https://www.vexrobotics.com/media/catalog/product/cache/1/image/9df78eab33525d08d6e5fb8d27136e95/2/1/217-4243.jpg)

### Potentiometer / Pot
A sensor that can tell the angle of some part of the robot, like an arm or turret. Unlike an encoder, it stores an absolute position. For example, 0 degrees will always be the same position even if the robot is power cycled. However, they can only rotate a limited distance.
![pot](https://upload.wikimedia.org/wikipedia/commons/b/b5/Potentiometer.jpg)

### Raspberry Pi
A single board computer running Linux. We used one for vision processing in the 2017 season.
![rpi](https://upload.wikimedia.org/wikipedia/commons/e/e6/Raspberry-Pi-3-Flat-Top.jpg)

### roboRIO
The roboRIO is the brains of the robot. It runs the primary robot code and sends signals to the motor controller.
![roborio](http://s7d5.scene7.com/is/image/ni/03251405?$ni-card-md$)

### Solenoid
An electronic valve that is switched on and off by the PCM to operate pneumatic cylinders on the robot.
![solenoid](https://cdn3.volusion.com/vyfsn.knvgw/v/vspfiles/photos/am-2343-2.jpg?1442240393)

### Teleoperated / Teleop
The portion of the match where drivers are allowed to use joysticks to control the robot. Usually 2:15.

### Vision / Computer Vision
Using a camera on the robot to track game objects.
![vision](https://files.slack.com/files-pri/T21E0CFS9-F41A72W58/img_0055.jpg)