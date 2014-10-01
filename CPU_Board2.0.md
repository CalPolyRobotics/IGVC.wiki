# CPU Decision 
   

## Block Description
 The main processing core for the electronics control board.  Will take inputs from sensors and output to actuators. Input/output should happen in a timely manner and without missing sensor inputs.

## System Specs

* Speed 
 * 16MHz - 200 Mhz
 * needs to support real time operation 
 * FPU would be a plus
* Safety
 * needs to support real time operation 
 * Lock Step protection would be a plus
 * must have responsive peripheral 
* Cost
 * $3 - $15 easy to purchase
 * Programming method needs to be feasible 
* Flexibility- Needs to be a controller that has :
 * 5-10 hardware timers
 * 1-2 SPI peripherals
 * 1-2 UART or USB 
 * Must support a parallel bus communication protocol like  I2C, LIN, Can
 * Support hardware ISR
 * Support GPIO 30-90 ports 
* Ease of use
 * hardware
  * easy to implement and  layout
 * Software 
  * Must have  Easy to use  Compiler support
  * must have Feasible  software libraries(should not require 40 lines to initiate an spi peripheral )

## Candidates
CPU | Picture|Datasheet | Specs
:-- |:--: |:--: | --:
SAM4S ARM Cortex-M4  | ![](http://www.atmel.com/Images/banner_sam4s.jpg) | [Datasheet](http://datasheet.octopart.com/ATSAM4S16CA-AU-Atmel-datasheet-24967523.pdf)  | <ul> <li>SAM4S Series 120 MHz 1 MB Flash 128 kB SRAM 32-Bit Microcontroller - </li>$14 <li>LQFP-100</li> <li>Made By Atmel</li></ul>
Atmega 2560 |  ![](http://www.atmel.com/Images/banner_megaavr.jpg)| [Datasheet](http://datasheet.octopart.com/ATMEGA2560V8AU-Atmel-datasheet-24967521.pdf)  | <ul> <li>ATmega Series 8 MHz 256 KB Flash 8 KB SRAM 8-Bit Microcontroller - TQFP-100 - </li><li>$7.62 </li> <li>Made By Atmel</li></ul>
STM32F407VGT6 | ![](http://sigma.octopart.com/311020/image/STMicroelectronics-STM32F407IET6.jpg) | [Datasheet](http://datasheet.octopart.com/STM32F407VGT6-STMicroelectronics-datasheet-12357803.pdf)  |  <ul> <li>IC, MCU, 32BIT, 1MB FLASH, 100LQFP; Controller Family/Series:(ARM Cortex) STM32; Core Size:32bit; No. of I/O's:82; Supply Voltage Range:1.8V to 3.6v - TQFP-100 - </li><li>$12.45 </li> <li>Made By stm</li></ul>
  TM4C123GH6PM    | ![](http://www.ti.com/graphics/folders/partimages/TM4C123GH6PM.jpg) | [Datasheet](http://octopart-clicks.com/click/hltrack?sig=0efbe93&at=physicalpart&hlid=16678116) | <ul> <li> Tiva C Series Microcontroller 64-LQFP -40 to 85 ARM M4 80 mhz</li><li>$9.09 </li> <li>Made By TI</li></ul>
TMS5700432APZQQ1 | ![](http://sigma.octopart.com/31567191/image/Texas-Instruments-TMS5700432APZQQ1.jpg) | [Datasheet](http://octopart-clicks.com/click/hltrack?sig=0a479ea&at=physicalpart&hlid=16680537) | <ul> <li> 16- and 32-Bit RISC Flash Microcontroller  100-LQFP -40 to 85 ARM r4 80 mhz</li><li>$9.23 </li> <li>Made By TI</li></ul>  
## Decision Matrix
Device | cost (X3) | speed (X3) | safty (X5) | Ease of use software (X4) | ease of use hardware (X4) | Sum
:-- |:--: |:--: | --:|:-- |:--: |:--: | --:
SAM4S ARM Cortex-M4 | 3(9)  | 8(24) | 6(30) | 6(30) | 5(20) | 107 3rd
Atmega 2560 | 2(6)  | 2(6) |3 (15) | 9 (36) | 9 (36) | 99  5th 
STM32F407VGT6 | 7(21)  | 8(24) | 6(30) | 25 (10) | 5 (20)  | 105 4th 
TMS5700432APZQQ1 | (5)(15)  | 8(24) | 9 (45) | 7 (28) | 7 (28) |  140 1rst 
TM4C123GH6PM | (4)(12)| 8(24) | 6 (36) | 7 (28) | 5 (20) | 114 2nd

## Conclusion

after careful consideration our final MCU choice will be the TMS5700432APZQQ1. This has an  80MHz r4. plenty of peripherals and is intended for  Real time automated applications. [datasheet](http://www.ti.com/lit/ug/spnu517a/spnu517a.pdf)