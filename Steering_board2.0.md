# Steering Actuation Board
   

## Block Description
 This board/chip will take in logic inputs from a microcontroller and output the correct voltages/current for a steering actuator.  The steering actuator is an already installed 24v 10A peak wheelchair motor attached in parallel to the existing steering system.
![](http://i.imgur.com/w4hTaJs.jpg)
## Background
 The steering system is an Ackermann steering system.  It prevents wheel slippage by turning the wheels at different angles during a turn as shown in the figure below.  We are using this model to implement a control system for steering our golf cart.
![](http://upload.wikimedia.org/wikipedia/commons/thumb/a/a0/Ackermann_turning.svg/1280px-Ackermann_turning.svg.png)
 The model is based on the ackerman condition  cot(δo) − cot(δi)= w/l
## System Specs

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