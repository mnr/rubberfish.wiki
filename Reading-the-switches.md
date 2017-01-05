# Reading the Vent, Heat and Light switch

This is simplicity itself. I pull 3 volts from the ATX power supply, feed it through the switch, then run it to [GPIO pins](Raspberry-Pi-GPIO-Pinout) on the Raspberry Pi. I'm not using zener diodes to limit the voltage because I trust the voltage coming out of the power supply is clean.
