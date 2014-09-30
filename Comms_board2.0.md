# Communication Decision 
   

## Block Description

![](http://i.imgur.com/up3GV6F.png)
In our overall design spec we want to focus on ease of use. For this design we plan on having two major forms of communication Ethernet and Serial UART. From our previous design we already have a working FTDI circuit therefore we will  keep that design for this revision. However, bellow we are going to explore various options to ensure that we can perform basic Ethernet communication.

## System Specs

* Speed 
* Cost
 * $3 - $15 easy to purchase and does not require a lot of external components
* Ease of use
 * hardware
  * Must not require a great deal of difficulty to implement
  * Must have some form of power isolation
  * Must conform to all the IEEE Ethernet PHY specs
  * Must have the MAC layer implement
 * Software 
  * Must have a working Ethernet stack 
## Candidates
CPU | Picture|Datasheet | Specs
:-- |:--: |:--: | --:
 | [Datasheet](http://datasheet.octopart.com/ATSAM4S16CA-AU-Atmel-datasheet-24967523.pdf)  | 
Atmega 2560 |  ![](http://www.atmel.com/Images/banner_megaavr.jpg)| [Datasheet](http://datasheet.octopart.com/ATMEGA2560V8AU-Atmel-datasheet-24967521.pdf)  | <ul> <li>ATmega Series 8 MHz 256 KB Flash 8 KB SRAM 8-Bit Microcontroller - TQFP-100 - </li><li>$7.62 </li> <li>Made By Atmel</li></ul>
## Decision Matrix
Device | cost (X3) | speed (X3) | safty (X5) | Ease of use software (X4) | ease of use hardware (X4) | Sum
:-- |:--: |:--: | --:|:-- |:--: |:--: | --:
SAM4S ARM Cortex-M4 | 3(9)  | 8(24) | 6(30) | 6(30) | 5(20) | 107 3rd
Atmega 2560 | 2(6)  | 2(6) |3 (15) | 9 (36) | 9 (36) | 99  5th 
STM32F407VGT6 | 7(21)  | 8(24) | 6(30) | 25 (10) | 5 (20)  | 105 4th 
TMS5700432APZQQ1 | (5)(15)  | 8(24) | 9 (45) | 7 (28) | 7 (28) |  140 1rst 
TM4C123GH6PM | (4)(12)| 8(24) | 6 (36) | 7 (28) | 5 (20) | 114 2nd

## Conclusion

after careful consideration our final MCU choice will be the TMS5700432APZQQ1. This has an  80MHz r4. plenty of peripherals and is intended for  Real time automated applications. 