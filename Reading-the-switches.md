# Reading the Vent, Heat and Light switch

This should be simplicity itself. In box_controls.py I pull 3 volts from the ATX power supply, feed it through the switch, then run it to [GPIO pins](Raspberry-Pi-GPIO-Pinout) on the Raspberry Pi. I'm not using zener diodes to limit the voltage because I trust the voltage coming out of the power supply is clean.

But I want to have the switches generate an interrupt, which I'll then catch with a handler to do something interesting. I've tried building a function inside of box_controls that can be called from an outside module to set up the IRQ - but I've out trickied myself. Passing an object as a function doesn't seem to bring along all the necessary parts. Rewriting it so that it does will probably create an overly complex call. I'll find an easier way.
