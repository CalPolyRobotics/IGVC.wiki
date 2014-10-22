# Me 507 - Cal Poly Robotics Club 2.0 controller board 

## Overall Specs
* Safety:  The golf cart needs to maintain safe temperature envelopes for all important components. The golf cart must not hit any persons or objects.  The battery needs to notify the user when it is low on charge.
* Speed: The golf cart needs to be responsive to user and sensor inputs.
* Cost: The golf cart and all its components should be kept within the budget set out by the Robotics Club
* Flexibility:   The board should be able to support a wide range of IO and communication
* Communication - Via ethernet or UART
* Ease of use:
 * The board hardware should be easily routable and external IO and communication connectors should be easily usable.  
 * The board should be easy to program.  The old board code should be easily portable to the new board.

## Task diagram 

![](http://i.imgur.com/76aHZj8.png)

## High level System 

![](http://i.imgur.com/fqgggvH.png) 

* [CPU](CPU_Board2.0)
* [Displacement Sensor](Displacement_board2.0)
* [Steering Controller](Steering_board2.0)
* [Low level object recognition](Sonar_board2.0)
* [Temp](Temp_board2.0)
* [Battery Monitor](Bat_board2.0)
* [Wheel Sensor](Wheel_board2.0)
* [lights](Light_board2.0)
* [Communication](Comms_board2.0)
* [FPGA](FPGA_board2.0)
* [FNR Controller](FNR_board2.0)
* [PM Controller](Pm_board2.0)

## Schematics Blocks
* [MCU block](mcu_schematics2.0)
* [FTDI Block](FTDI_schematics2.0)
* [Ethernet Block](Ethernet_schematics2.0)
* [FPGA Block](FPGA_schematics2.0)
* [Sensor Connectors](sensors_schematics2.0)
* [Power management Block](PM_schematics2.0)
* [FNR Block](FNR_schematics2.0)
* [Battery  Block](bat_schematics2.0)
* [Temp Block](temp_schematics2.0)
* [Steering Block](steer_schematics2.0)

### Inhouse procedure

* [Schematics and layout rules](rulesschematics2.0)

