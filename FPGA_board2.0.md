# FPGA Decision 
   

## Block Description

 Safety and Reliability are our major concern with the new design. Therefore to ensure that we never miss a measurement we are trying to push all our sampling to hardware. 

## System Specs

* Speed 
 * 80 -160 Mhz 
* Cost
 * $3 - $15 easy to purchase
 * Programming method needs to be feasible
*Size
 * Needs to have at lease 6000 logical gates 

## Candidates
CPU | Picture|Datasheet | Specs
:-- |:--: |:--: | --:
 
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