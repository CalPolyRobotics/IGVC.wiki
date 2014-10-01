Welcome to the CPRC-IGVC wiki!

![](https://raw.githubusercontent.com/CalPolyRobotics/IGVC/master/Images/vehicle.jpg)

## Summary
The _Autonomous Golf Cart Project_, also known as the _Intelligent Ground Vehicle Collaboration_ or _IGVC_, is an academic project being developed as a part of the California Polytechnic University Robotics Club (CPRC). The goal of the IGVC is to create a fully autonomous golf cart capable of navigating around the Cal Poly campus. The IGVC golf cart is equipped with technologies such as LIDAR, stereoscopic camera vision, sonar rangefinders, GPS, hall effects, and various other sensors. IGVC is an ongoing project, with a completion goal of summer 2016.

[Milestone 1 Demo Video](https://www.youtube.com/watch?v=q6NCcK1y2hc&feature=youtu.be)

***

## History
The Autonomous Golf Cart Project was started in the spring of 2013 by Mechanical Engineer Tim Jung and Computer Engineer Michael Roberts. The original team was composed of previous members of the Intelligent Ground Vehicle Competition team Ian Wilson, Eli Rodgers, Kyle Kruse, and Jordan Lin. The project received official recognition and funding from the Cal Poly Robotics Club in September 2013, and rapidly grew in size over the next academic quarter. 

On November 2nd, 2013 IGVC achieved its first milestone, autonomously controlling throttle and forward/reverse via arduino microcontroller. Combined with a forward mounted sonar rangefinder allowed the golf cart to detect an object in front of it, stop, and reverse direction. 

***

## Sponsors
* **CPRC**
 * $1,000, tools, facilities, advice from senior members.
* **Cal Poly CP Connect**
 * Provided $5000 grant.
* **[Bay Area Circuits](http://bayareacircuits.com/)**
 * Donated PCB fabrication services
* **Maxbotix**
 * Discounted ultrasonic sensors

***

## Design Areas
### Electrical and Hardware
#### Original electronics
The original golf cart electronics consisted of a proprietary EZGO motor controller, the electric drive motor, and accelerator pedal potentiometer. The gearshift mechanically reverses the current through the motor to change direction. The steering and brakes were completely mechanical. Three 12V marine batteries supplied power to the cart through a heavy-duty solenoid.

#### New electronics
* [New Controller board  ME507](NewBoard)

The golf cart drive motor is a one horsepower, DC shunt motor controlled by an Alltrax Golf Cart Motor Controller. A 24V electric wheelchair motor has been coupled to a parallel steering column retrofitted to the steering rack. The motor is driven by a MOSFET H-bridge through the main board, and will allow the computer to electronically steer the vehicle. 

The IGVC will eventually overhaul the braking system to install electronically-controlled, pneumatic brakes. The current brakes are old and not powerful enough to rapidly brake the vehicle. The primary barrier is lack of funding to obtain the parts necessary for the pneumatics. 

The original accelerator, a potentiometer linked to the pedal, is emulated by a digital potentiometer. A relay switches between between using the pedal potentiometer and the digital potentiometer. The motor controller uses the potentiometer input to control the speed of the drive motor. In order to allow the computer to control the forward, neutral, and reverse states of the golf cart, the team had to replace the mechanical gearshift with an electronically-controlled one. A series of heavy-duty solenoids in an H-bridge arrangement now controls current direction through the drive motor. 

Additionally, the original golf cart did not have lighting so the team has retrofitted a blinker and headlight system to improve road safety and user experience.

The newly-designed main controller board of the IGVC will house the micro controller unit, electrical controls, sensor interfaces, power systems, and communications. It will send sensor data and receive commands from the BeagleBoard xM and acts at the middleman between AI logic and electromechanical devices.

#### Sensors
The SICK LMS-111 LIDAR, a $5000 component, will be our primary object detection sensor. It will allow us to map the terrain in front of the golf cart, including moving objects.

Sets of two sonar sensors are fitted onto the front, right, and left sides. Each sonar, activated one at a time, delivers an analog signal used to create a description of the golf cart’s immediate surroundings. This feature is used for activities that require avoiding collisions such as pedestrian detection and parking.

A hall effect sensor will track the passing of magnets attached along the inner rim of the front wheel. By counting the number of magnets that have passed in a certain time period, the computer can calculate the the RPM of the wheels and speed of the vehicle.

A linear encoder is connected to the main steering rack to measure the steering angle of the wheels with respect to the golf cart. This gives us information on the direction we will move in.

The long-term goal of our project is to add cameras with computer vision to our object detection system.
***

### Mechanical
The bumper is currently being designed to protect the rider and the LIDAR.  It will be designed for low speed crashes and will provide places for the front lights and sensors. Models involving a high density foams and spring system to dissipate energy in the event of a crash are being developed.  It will also use tube stock for the majority of the structure.

The sonar sensors require a fixed direction for each test, but between tests they might need to be moved.  The sonar mounts were also designed to attach to a rail system on the bottom of the golf cart.  The sonar mounts allow the sonar to slide on the rail and rotate into place for each test.  They were laser cut from acrylic in the student machine shop and hand assembled.

***

### Software
The golf cart is controlled by a BeagleBoard xM and an ATmega2560 microcontroller. These two devices communicate with a custom protocol over a serial interface. The BeagleBoard runs a Robot Operating System (ROS) environment and is responsible for the AI. The BeagleBoard gets most of the data from the ATmega2560, but directly interfaces with the LIDAR, the IMU, and the GPS. 

The ATmega is located on a separate PCB and is in charge of interfacing with most sensors and controllers. The ATmega runs a Real Time Operating System (RTOS) known as freeRTOS which allows for concurrent, thread based programming. The ATmega is programmed entirely in C.

* [RTOS Firmware](RTOS)
* [ROS](NewBoard)

***

### Safety
During the design phase of the Autonomous Golf cart project, it was decided that certain safety systems were required. The primary safety system is an Emergency Stop Button (E-Stop), which cuts power to the DC motor when pressed. This allows for quick emergency stops.

The second safety system is a “dead man switch” in the accelerator pedal of the golf cart. This switch requires a driver to be present and consciously depressing the pedal in order for the golf cart’s autonomous mode to be engaged.

***

## Meeting Times
* Thursday
 * General Design Meeting 6pm - 9pm @ Club room
* Saturday
 * Build day 10am - 4pm @ Club room

***

![](https://raw.github.com/jleija42/CPRC-IGVC/master/Images/justin%20kyle%20working.jpg)