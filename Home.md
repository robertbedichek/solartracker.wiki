# Hydraulically-Operated Solar Tracker
## Overview

This system moves solar panels to keep them pointed at the sun, to maximize solar power generation.

The system is composed of a set of solar panels mounted on a movable frame that moves to track the sun.  The movable frame is connected a fixed frame through a set of hinges.  The fixed frame is bolted to a roof.  A double-acting hydraulic piston connects to the two frames and and controls the angle formed between the frames.  A DC motor drives a hydraulic pump that generates hydraulic pressure on one or the other of the piston's ports, depending on the polarity of the voltage applied to the motor.  In addition, there is a check valve on the "go up" hydraulic path that serves to keep the panels from falling over time after it is put into some position.  This check valve has a solenoid that, when activated, allows the panels to go down.

An Arduino controller controls the hydraulic motor and the check valve in order to position the panels.  It takes in a number of inputs:

* Panel position, via a draw-string position sensor that generates a DC voltage in the range of zero to five volts.
* Sun angle sensor, which is pair of tiny solar panels that each generate DC voltages in the range of zero to five volts.
* System voltage, in the range of 8..13V
* Battery pack temperature using this [temperature sensor](https://learn.adafruit.com/tmp36-temperature-sensor)
* Wind speed sensor, which generates a DC voltage in the range of 0.4 to 2 volts.
* Motor current, which is in the range of zero to 90 amps

All of these values are encoded as DC voltages that are fed to Arduino A/D inputs.  This is the [Arudino](https://github.com/robertbedichek/solartracker/blob/main/KTA-223%20Manual%20v15.pdf)




This is a manual way to make the panels go up and down without needing the Arduino controller working using this
[manual-control pendant](https://github.com/robertbedichek/solartracker/blob/main/contactor_wiring_diagram.pdf)


