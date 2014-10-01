# Steering Actuation Board
   

## Block Description
 This board/chip will take in logic inputs from a microcontroller and output the correct voltages/current for a steering actuator.  The steering actuator is an already installed 24v 10A peak wheelchair motor attached in parallel to the existing steering system.
![](http://i.imgur.com/w4hTaJs.jpg)
![](http://i.imgur.com/mYgpSii.jpg)
## Background
 The steering system is an Ackermann steering system.  It prevents wheel slippage by turning the wheels at different angles during a turn as shown in the figure below.  We are using this model to implement a control system for steering our golf cart.

![](http://i.imgur.com/fcfHX5F.png)

 The model is based on the Ackerman condition:  cot(δo) − cot(δi)= w/l.  We can obtain the angle of the wheels from a wheel angle sensor (outlined on the Wheel Sensor page). We can then use those angles to get a single turn angle with:cot(δ)= (cot(δo) + cot(δi))/2.  We can use that to find the turn radius for the center of mass of the golf cart around the mutual center of rotation:
![](http://www4a.wolframalpha.com/Calculate/MSP/MSP31891i31668af97605a0000019dib768fad7g4fi?MSPStoreType=image/gif&s=63&w=142.&h=28.).  'a' is the distance from the center of the back wheel to the center of mass.
## System Specs (motor controller board)

* Speed:
 * updates fast enough to implement a control loop
* Safety
 * limits current per channel to less than 10A
 * protects against overheating by shutting down
* Cost
 * $8-15
* Flexibility:
 * Easy to replace board, chip, and steering actuator
* Ease of use:
 * Software:
  * Takes PWM inputs from a microcontroller
 * Hardware:
  * Errors are easy to debug

## Conclusion