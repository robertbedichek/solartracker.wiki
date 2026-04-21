
## History As of December 2021-March 2026

Here is a picture of an older version of the the controller with a battery pack, contactor, and other electronics on a work bench:

<img src="https://github.com/robertbedichek/solartracker/blob/main/solar_tracker_controller_on_bench_close_up_nov15_2021.jpg" border="10" alt="controller" height=60% width=60%>

The battery pack proved problematic, so I removed it and substituted the 100A power supply.  Much simpler and I no longer have to worry about thermal runaway in the battery, keep the battery charge-balanced, measuring its temperature, etc.  

This version of the controller also used a 500A contactor (common name for a relay that switches large currents) to control the polarity of the power delivered to the hydraulic motor.  In one polarity, the pump would extend the panels and in the other, the panels would retract.  However, this relay failed and I decided to simplify the design by connecting the 100A power supply directly to the motor (through a shunt, for measuring motor current).  The idea was to simplify the design and this worked.  I no longer needed the contactor, so didn't have to worry about another one failing.  It also meant that I didn't need two low-current relays to control the contractor and I didn't need the Arduino code to control those relays.  Instead I just turned on the big motor power supply when I wanted the panels to go up and the small solenoid supply when I wanted the panels to gently retract (letting gravity do the work).

## Earlier History and motivation

In 2009 I had a new Mings (Metal Inert Gas) welder, was installing some solar panels, and had never done anything with hydraulics.  I built a solar tracker with aluminum rectangular tubing, a hydraulic pump, a hydraulic piston.  I did this to get better at welding aluminum, learn something about hydraulics, and have some fun.  I had it controlled by a Mac Mini, using cron scripts driving Phidgets relay boards.  That worked for a few years, but in time the panels would not stay up.  In 2021, I resolved to reengineer the system to solve the problem of the movable part not staying up and to make it independent of an external system like the Mac (though the Mac had been rock solid in its control of this and many other things).  I also had a box of Arduinos and thought that such a controller was good match for the problem, not too powerful, complex, or power hungry.  I picked the Ocean Controls KTA-223v3, which I had purchased ten years prior but had never used.  I had never built a lithium-ion pack and I had 100 18650s that I had bought two years prior, so I built a pack using a spot welder that I jointly own with another builder.  And although I had used git for years at work, I had never made significant use of GitHub, so that was another opportunity to do things in a more modern and maintainable way.

## (Older) Technical Details


A contactor routed 4VDC from the battery to the motor.  Here is the contactor:

<a href="https://github.com/robertbedichek/solartracker/blob/main/12%20Volt%20DC%20Reversing%20Solenoid%20For%20Permanent%20Magnet%20Motors%20J%26N%20Electric%20LRW6000%20%7C%20DC%20Relays%20Contactors%20%26%20Solenoids%20%7C%20Re.pdf" border="10" alt="contactor">Contactor</a>

I used 4V instead of the nominal working voltage of 12 volts for the pump's motor as I wanted the panels to go up and down more smoothly and quietly than they did when I used 12 volts.

This contactor and check valve are controlled by an Arduino controller. The controller takes in a number of inputs:

* Panel position, via a [draw-string position sensor](https://github.com/robertbedichek/solartracker/blob/main/draw_wire_sensor_1.png),   [draw-wire page 2](https://github.com/robertbedichek/solartracker/blob/main/draw_wire_sensor_2.png) that generates a DC voltage in the range of zero to five volts.
* Sun angle sensor, which is pair of tiny solar panels that each generate DC voltages in the range of zero to five volts.
* System voltage, in the range of 8..13V
* Battery pack temperature using this [temperature sensor](https://learn.adafruit.com/tmp36-temperature-sensor)
* [Wind speed sensor](https://github.com/robertbedichek/solartracker/blob/main/anemometer.pdf), which generates a DC voltage in the range of 0.4 to 2 volts.
* [Motor current sensor](https://github.com/robertbedichek/solartracker/blob/main/DC%20Voltage%20and%20Current%20Sense%20PCB%20with%20Analog%20Output.pdf), which is in the range of zero to 90 amps

All of these values are encoded as DC voltages that are fed to Arduino A/D inputs.  This is the [Arduino controller, the model KTA-223v3 from Ocean Controls](https://github.com/robertbedichek/solartracker/blob/main/KTA-223%20Manual%20v15.pdf)

[This is a picture of the controller](https://github.com/robertbedichek/solartracker/blob/main/solar_tracker_controller_on_bench_close_up_nov15_2021.jpg)

The power comes from a tapped asymmetrical 3S lithium-ion pack built with 28 [LG 18650 cells](https://github.com/robertbedichek/solartracker/blob/main/LG_18650_specification.pdf).  The first stage has 20 cells in parallel and the second and third stages have four cells in parallel each.  The first stage generates the 4V power for the hydraulic motor and the combination all all three stages generates the 12 volts used by everything else (the Arduino, the contactor's control inputs, wind speed sensor, etc.). A [BMS](https://github.com/robertbedichek/solartracker/blob/main/BMS_image1.png),  [BMS-page2](https://github.com/robertbedichek/solartracker/blob/main/BMS_image2.png) controls and protects the battery pack.  Each of the LG cells can deliver 10 amps, so the peak current of the 4V tap is 200 amps and the peak of the 12V tap is 40 amps.  I have measured as high as 70 amps on the 4V line.  This happens when the hydraulic piston reaches the end of its travel in either direction.  In normal operation, the piston always stops before it reaches the end of its travel as the controller, using the draw-string input, stops the pump when it reaches the high or low limits.


In order to make the controller work, I modified the [Ocean Controls circuit board](https://github.com/robertbedichek/solartracker/blob/main/KTA-223v3_sch.pdf).  I removed the four pull-up resistors (R16..R19) on the output of the opto-isolators so that I could use more of the Arduino analog inputs.  I also used the built-in I2C interface in the [ATMega328P microcontroller](https://github.com/robertbedichek/solartracker/blob/main/Atmel-7810-Automotive-Microcontrollers-ATmega328P_Datasheet.pdf) for communication with an Adafruit LCD display and key buttons as well as a real time clock.  This required that I moved the control of the RS-485 transmit driver to another output.


