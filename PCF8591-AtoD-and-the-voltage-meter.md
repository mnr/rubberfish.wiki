The voltage meter on the front panel doesn't actually mean what you might think. The meter isn't controlled by any meaningful voltage - instead, it's controlled by the Raspberry Pi and can indicate anything it's programmed to show.
<img src="https://github.com/mnr/rubberfish/wiki/images/voltageMeter.jpg" width=300px">

This is done with the PCF8591 Analog to Digital module and a transistor.

I'm using a uxcell PCF8591 AD DA Converter Module Analog to Digital to Conversion I purchased from [Amazon](https://www.amazon.com/dp/B00BXX4UWC/ref=cm_sw_r_cp_tai_h9YHxb6XA7KM3). The board appears to be set up for sensor experimentation since it has three sensors that can be read (thermistor, photo resistor, and potentiometer). It also has one Digital to Analog pin going out. It connects to the Raspberry Pi using an I2C interface. I paid less than $10 for this board. 

<img src="https://github.com/mnr/rubberfish/wiki/images/pcf8591.jpg" width=500px">



npn transistor

<img src="https://github.com/mnr/rubberfish/wiki/images/transistorGain.jpg" width=500px">
My gratitude to [Backyard Brains](https://backyardbrains.com/experiments/transistorDesign)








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
2. [control code for the PCF8591](http://blog.chrysocome.net/2012/12/i2c-analog-to-digital-converter.html)
3. [more control code for the PCF8591]( http://brainfyre.wordpress.com/2012/10/25/pcf8591-yl-40-ad-da-module-review/)