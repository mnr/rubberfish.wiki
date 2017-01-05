The voltage meter on the front panel of the circuit box is controlled by 

npn transistor

<img src="https://github.com/mnr/rubberfish/wiki/images/pcf8591.jpg" width=500px">

<img src="https://github.com/mnr/rubberfish/wiki/images/voltageMeter.jpg" width=500px">

<img src="https://github.com/mnr/rubberfish/wiki/images/transistorGain.jpg" width=500px">
My gratitude to [Backyard Brains](https://backyardbrains.com/experiments/transistorDesign)




uxcell PCF8591 AD DA Converter Module Analog to Digital to Conversion

## my version of the board
temp, light, a2d, d2a, jumpers, i2c

## connecting to the raspberry gpio


|---|---|---|---|
|---|---|---|---|
| voltage meter | Analog Out | gnd |  |
|  | Analog in 3 | gnd |  |
|  | Analog in 2 | Input 2 |  |
|  | Analog in 1 | Input 1 |  |
|  | Analog in 0 | Input 0 |  |
.


## configuring the board

## communicating with the device

# References
1. [NXP documentation for the PCF8591 chip](http://www.nxp.com/documents/data_sheet/PCF8591.pdf)
2. Available from [Amazon](https://www.amazon.com/dp/B00BXX4UWC/ref=cm_sw_r_cp_tai_h9YHxb6XA7KM3)
3. [control code for the PCF8591](http://blog.chrysocome.net/2012/12/i2c-analog-to-digital-converter.html)
4. [more control code for the PCF8591]( http://brainfyre.wordpress.com/2012/10/25/pcf8591-yl-40-ad-da-module-review/)