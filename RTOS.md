## Tasks

### Main Task

The main task initializes all the components on the board not initialized by another task and then goes to sleep indefinitely. The code for this task is in main.c.

### ADC Task

The ADC task is in charge of initializing the ADC, handling ADC interrupts, and cycling the ADC through all the analog ports that have been requested. The code for the ADC task is in ADC.c.

### Steering Task

The Steering task is responsible for setting the steering wheel to the correct angle. It receives a linear potentiometer value from ROS and compares it to current linear potentiometer value and adjusts the steering wheel accordingly. The code for the Steering task in in Components/Steering/Steering.c.

## Interrupt Driven Components

### Hall Effect

The hall effect sensor is driven by pin change interrupts. The code for the Hall Effect sensor is in Components/Speed/HallEffect.c

### Sonar

The sonar sensors are all on analog input pins. The sonar initialization function requests ADC reads for each sonar and reports the value when requested by ROS. The code for the sonar sensors is in Components/Sonar/Sonar.c.

## Communication

### USART Hardware

The code to control the USART on the ATmega is in usart.c. This USART is used by the communication protocol to talk to ROS so any debug information sent using the USART will corrupt the communication protocol.


### Communication Protocol

The implementation of the communication protocol is in serial.c. The communication is entirely interrupt driven and requires no tasks. It uses code in protocol.c to execute commands and get the state of various sensors.