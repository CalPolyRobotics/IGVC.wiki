# Battery Monitoring Circuit Decision 
   

## Block Description
 The battery monitor circuit will monitor voltage, current and capacity of the battery.  It will also allow us to charge the batteries individually without changing the charger position.

## System Specs
Range: * Voltage: 12-36V
* Current: >12 Amp max
* Capacity: 50-100 Ah
* Battery Life: milliOhms
Resolution: +-2%
Accuracy: +-5%
Data Rate: Fast enough to tell us if something is wrong with the battery.

## Candidates
BMS | Datasheet | Specs
:-- |:--: | --:
MM912 637D1  | [Datasheet](http://cache.freescale.com/files/analog/doc/data_sheet/MM912_637D1.pdf)  | <ul> <li>MM912 637 12v Lead Acid Battery Monitoring</li>$5.45 <li>QFN-48</li> <li>Made By Freescale</li></ul>
ADC088S022 | [Datasheet](http://www.ti.com/lit/ds/symlink/adc088s022.pdf)  | <ul> <li>8-Channel ADC, 50-200 ksps - 16-TSSOP - </li><li>$3.11 </li> <li>Made By TI</li></ul>
## Decision Matrix
Device | cost (X3) | speed (X3) | safety (X5) | Ease of use software (X4) | ease of use hardware (X4) | Sum
:-- |:--: |:--: | --:|:-- |:--: |:--: | --:
MM912 637D1 | 2(6)  | 6(18) | 6(30) | 6(24) | 4(16) | 94 1st
ADC088S022 | 3(9)  | 4(12) |3 (15) | 2 (10) | 6 (24) | 70  2nd 
## Conclusion

We decided on the Freescale battery monitoring system because it does everything on one chip.  The ADC would have to be set up and programmed for each individual function to match the battery monitor IC.