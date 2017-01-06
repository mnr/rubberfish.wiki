For audio amplification, I originally tried a LM386N Low Voltage Audio Power Amplifier. These chips are easy to wire up and don't use much current - but it was really noisy with lots of static. I suspect it came from sloppy grounding and power. If I knew more, I probably could have done something to isolate and improve the power.

Instead, I bought a [PAM8406 MiNi Amplifier Board Module(5W+5W) D Class Amplifier Board](https://www.amazon.com/gp/product/B017CWRYD4). This module cost less than $10, was also easy to wire up and provided two channels at five watts apiece.

<img src="https://github.com/mnr/rubberfish/wiki/images/PAM8406.jpg" width="500px">

For input, I've connected the Raspberry Pi audio to the PAM8406. 

For output, I've connected:
* One channel to a small speaker inside the circuit box. 
* The other channel is used to provide a signal to drive the mouth. This signal goes to an [op amp](TL082-Op-Amp), which then [drives the motor](L293-Quadruple-Half-H-Motor-Driver). I can control the sensitivity of the mouth by changing the volume of the audio amplifier. 

Having a stereo audio amplifier allows me to control the volume separately from the sensitivity of the mouth.


I also use the microphone built into the Logitech web cam.