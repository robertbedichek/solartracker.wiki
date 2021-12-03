# Hydraulically-Operated Solar Tracker
## Overview

This system moves solar panels to keep them pointed at the sun, to maximize solar power generation.

The system is composed of a set of solar panels mounted on a movable frame that moves to track the sun.  The movable frame is connected a fixed frame through a set of hinges.  The fixed frame is bolted to a roof.  A double-acting hydraulic piston connects to the two frames and and controls the angle formed between the frames.  A DC motor drives a hydraulic pump that generates hydraulic pressure on one or the other of the piston's ports, depending on the polarity of the voltage applied to the motor.  In addition, there is a check valve on the "go up" hydraulic path that serves to keep the panels from falling over time after it is put into some position.  This check valve has a solenoid that, when activated, allows the panels to go down.  A [contactor](https://github.com/robertbedichek/solartracker/blob/main/12%20Volt%20DC%20Reversing%20Solenoid%20For%20Permanent%20Magnet%20Motors%20J%26N%20Electric%20LRW6000%20%7C%20DC%20Relays%20Contactors%20%26%20Solenoids%20%7C%20Re.pdf) routes 4V to the motor.

This contactor is controlled by an Arduino controller.  This controller thus controls the hydraulic motor as well as a check valve in order to position the panels.  The controller takes in a number of inputs:

* Panel position, via a [draw-string position sensor](https://github.com/robertbedichek/solartracker/blob/main/draw_wire_sensor_1.png),   [draw-wire page 2](https://github.com/robertbedichek/solartracker/blob/main/draw_wire_sensor_2.png) that generates a DC voltage in the range of zero to five volts.
* Sun angle sensor, which is pair of tiny solar panels that each generate DC voltages in the range of zero to five volts.
* System voltage, in the range of 8..13V
* Battery pack temperature using this [temperature sensor](https://learn.adafruit.com/tmp36-temperature-sensor)
* [Wind speed sensor](https://github.com/robertbedichek/solartracker/blob/main/anemometer.pdf), which generates a DC voltage in the range of 0.4 to 2 volts.
* [Motor current sensor](https://github.com/robertbedichek/solartracker/blob/main/DC%20Voltage%20and%20Current%20Sense%20PCB%20with%20Analog%20Output.pdf), which is in the range of zero to 90 amps

All of these values are encoded as DC voltages that are fed to Arduino A/D inputs.  This is the [Arudino controller, the model KTA-223v3 from Ocean Controls](https://github.com/robertbedichek/solartracker/blob/main/KTA-223%20Manual%20v15.pdf)

[This is the Arduino control program](https://github.com/robertbedichek/solartracker/blob/main/SolarTracker.ino)

[This is a picture of the controller](https://github.com/robertbedichek/solartracker/blob/main/solar_tracker_controller_on_bench_close_up_nov15_2021.jpg)

The power comes from a tapped asymmetrical 3S lithium-ion pack built with 28 [LG 18650 cells](https://github.com/robertbedichek/solartracker/blob/main/LG_18650_specification.pdf).  The first stage has 20 cells in parallel and the second and third stages have four cells each.  The first stage generates the 4V power for the hydraulic motor and the combination all all three stages generates the 12 volts used by everything else (the Arduino, the contactor's control inputs, wind speed sensor, etc.). A [BMC](https://github.com/robertbedichek/solartracker/blob/main/BMS_image1.png),  [BMC-page2](https://github.com/robertbedichek/solartracker/blob/main/BMS_image2.png) controls and protects the battery pack.


There is manual control to allow one to make the panels go up and down without needing the Arduino controller to be working.  This manual control uses this
[manual-control pendant](https://github.com/robertbedichek/solartracker/blob/main/contactor_wiring_diagram.pdf).  The manual control directly drives the 12V inputs of the contactor, in parallel with the signals coming from the controller.

In order to make the controller work, I modified the [Ocean Controls circuit board](https://github.com/robertbedichek/solartracker/blob/main/KTA-223v3_sch.pdf).  I removed the four pull-up resistors (R16..R19) on the output of the otpo-isolators so that I could use more of the Arduino analog inputs.  I also used the built-in I2C interface in the [ATMega328P microcontroller](https://github.com/robertbedichek/solartracker/blob/main/Atmel-7810-Automotive-Microcontrollers-ATmega328P_Datasheet.pdf) for communication with an Adafruit LCD display and key buttons as well as a real time clock.  This required that I moved the control of the RS-485 transmit driver to another output.


