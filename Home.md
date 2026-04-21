# Hydraulically-Operated Solar Tracker
## Overview

This system moves solar panels to keep them pointed at the sun, to maximize solar power generation.  
<img width="1323" alt="image" src="https://github.com/user-attachments/assets/c4991dd9-38ab-473d-b11d-bcb747e8859a" />

This shot is from the underside of panels, showing hydraulic piston extended, Enphase micro inverters on the back of the LG Neon panels.

<img width="855" alt="image" src="https://github.com/user-attachments/assets/c338e238-692d-427f-b30a-029c22a0dc4a" />

Close up of the controller:

<img width="1038" alt="image" src="https://github.com/user-attachments/assets/dfc23f55-6a29-43f0-b516-807c63fe9ba0" />


## System Description (circa April 2026)

Here is a picture (December 2021) of the hydraulic part of the system before being reinstalled.  

 <img src="https://github.com/robertbedic
<img width="4284" height="5712" alt="IMG_1165" src="https://github.com/user-attachments/assets/93a5784f-1097-465c-b2bf-6d3744c57a8e" />
hek/solartracker/blob/main/hydraulic_motor_pump_in_garage.jpeg" border="10" alt="hydraulics" height=40% width=40%>

In this picture you can see the DC motor that turns a hydraulic pump.  This pump is connected to a double-acting piston that drives the movable part of the system up.  After installed on the roof, the movable part has four 420 watt solar panels affixed to it.  A controller turns on the hydraulic pump to drive the panels up. The controller is an Arudino, the Sparkfun Redboard.

The controller has three analog inputs that measure in the range of zero to 5VDC:

 * A draw-wire sensor used to determine panel position
 * A shunt-type current sensor used to measure hydraulic motor current
 * A Hall effect current sensor that measures one of the PV panel's current

The controller has two digital outputs that each controls an SSR (solid state relay).  These relays gate 240VAC that is delivered to two power supplies.  The first is the motor power supply, which delivers 12VDC at up to 100A to the hydraulic motor.  The second is the solenoid power supply that delivers 12VDC at up to 5A to a solenoid that is fitted to a check valve.  When the hydraulic power supply's SSR is enabled by the Arduino, the 100A power supply is powered and the hydraulic motor drives the panels up.  When the solenoid's SSR is enabled, the solenoid's power supply is powered and the solenoid releases the check valve on the "extend" side of the hydraulic piston.  This allows the panels to slowly retract.


[Click here to see the Arduino Sketch (the C source code) that has the controller's operational logic](https://github.com/robertbedichek/solartracker/blob/main/SolarTracker.ino)

## History As of December 2021-March 2026

Here is a picture of an older version of the the controller with a battery pack, contactor, and other electronics on a work bench:

<img src="https://github.com/robertbedichek/solartracker/blob/main/solar_tracker_controller_on_bench_close_up_nov15_2021.jpg" border="10" alt="controller" height=60% width=60%>

The battery pack proved problematic, so I removed it and substituted the 100A power supply.  Much simpler and I no longer has to worry about thermal runaway in the battery, keep the battery charge-balanced, measuring its temperature, etc.  

This version of the controller also used a 500A contactor (common name for a relay that switches large currents) to control the polarity of the power delivered to the hydraulic motor.  In one polarity, the pump would extend the panels and in the other, the panels would retract.  However, this relay failed and I decided to simplify the design by connecting the 100A power supply directly to the motor (through a shunt, for measuring motor current).  The idea was to simplify the design and this worked.  I no longer needed the contactor, so didn't have to worry about another one failing.  It also meant that I didn't need two low-current relays to control the contractor and I didn't need the Arduino code to control those relays.  Instead I just turned on the big motor power supply when I wanted the panels to go up and the small solenoid supply when I wanted the panels to gently retract (letting gravity do the work).

## Earlier History and motivation

In 2009 I had a new MIG welder, was installing some solar panels, and had never done anything with hydraulics.  I built a solar tracker with aluminum rectangular tubing, a hydraulic pump, a hydraulic piston.  I did this to get better at welding aluminum, learn something about hydraulics, and have some fun.  I had it controlled by a Mac Mini, using cron scripts driving Phidgets relay boards.  That worked for a few years, but in time the panels would not stay up.  In 2021, I resolved to reengineer the system to solve the problem of the movable part not staying up and to make it independent of an external system like the Mac (though the Mac had been rock solid in its control of this and many other things).  I also had a box of Arduinos and thought that such a controller was good match for the problem, not too powerful, complex, or power hungry.  I picked the Ocean Controls KTA-223v3, which I had purchased ten years prior but had never used.  I had never built a lithium-ion pack and I had 100 18650s that I had bought two years prior, so I built a pack using a spot welder that I jointly own with another builder.  And although I had used git for years at work, I had never made significant use of GitHub, so that was another opportunity to do things in a more modern and maintainable way.

## Technical Details

When installed on a roof, the system is composed of a set of solar panels mounted on a movable frame that moves to track the sun.  The movable frame is connected a fixed frame through a set of conventional stainless steel hinges.  The fixed frame is bolted to a roof.  A double-acting hydraulic piston connects to the two frames and and controls the angle formed between the frames.  A DC motor drives a hydraulic pump that generates hydraulic pressure on one or the other of the piston's ports, depending on the polarity of the voltage applied to the motor.  In addition, there is a check valve on the "go up" hydraulic path that serves to keep the panels from falling over time after it is put into some position.  This check valve has a solenoid that, when activated, allows the panels to go down.  A contactor routes 4V to the motor.  Here is the contactor:

<a href="https://github.com/robertbedichek/solartracker/blob/main/12%20Volt%20DC%20Reversing%20Solenoid%20For%20Permanent%20Magnet%20Motors%20J%26N%20Electric%20LRW6000%20%7C%20DC%20Relays%20Contactors%20%26%20Solenoids%20%7C%20Re.pdf" border="10" alt="contactor">Contactor</a>

I used 4V instead of the nominal working voltage of 12 volts for the pump's motor as I wanted the panels to go up and down more smoothly and quietly than they did when I used 12 volts.

This contactor and check valve are controlled by an Arduino controller. The controller takes in a number of inputs:

* Panel position, via a [draw-string position sensor](https://github.com/robertbedichek/solartracker/blob/main/draw_wire_sensor_1.png),   [draw-wire page 2](https://github.com/robertbedichek/solartracker/blob/main/draw_wire_sensor_2.png) that generates a DC voltage in the range of zero to five volts.
* Sun angle sensor, which is pair of tiny solar panels that each generate DC voltages in the range of zero to five volts.
* System voltage, in the range of 8..13V
* Battery pack temperature using this [temperature sensor](https://learn.adafruit.com/tmp36-temperature-sensor)
* [Wind speed sensor](https://github.com/robertbedichek/solartracker/blob/main/anemometer.pdf), which generates a DC voltage in the range of 0.4 to 2 volts.
* [Motor current sensor](https://github.com/robertbedichek/solartracker/blob/main/DC%20Voltage%20and%20Current%20Sense%20PCB%20with%20Analog%20Output.pdf), which is in the range of zero to 90 amps

All of these values are encoded as DC voltages that are fed to Arduino A/D inputs.  This is the [Arudino controller, the model KTA-223v3 from Ocean Controls](https://github.com/robertbedichek/solartracker/blob/main/KTA-223%20Manual%20v15.pdf)

[This is a picture of the controller](https://github.com/robertbedichek/solartracker/blob/main/solar_tracker_controller_on_bench_close_up_nov15_2021.jpg)

The power comes from a tapped asymmetrical 3S lithium-ion pack built with 28 [LG 18650 cells](https://github.com/robertbedichek/solartracker/blob/main/LG_18650_specification.pdf).  The first stage has 20 cells in parallel and the second and third stages have four cells in parallel each.  The first stage generates the 4V power for the hydraulic motor and the combination all all three stages generates the 12 volts used by everything else (the Arduino, the contactor's control inputs, wind speed sensor, etc.). A [BMC](https://github.com/robertbedichek/solartracker/blob/main/BMS_image1.png),  [BMC-page2](https://github.com/robertbedichek/solartracker/blob/main/BMS_image2.png) controls and protects the battery pack.  Each of the LG cells can deliver 10 amps, so the peak current of the 4V tap is 200 and the peak of the 12V tap is 40.  I have measured as high as 70A on the 4V line.  This happens when the hydraulic piston reaches the end of its travel in either direction.  In normal operation, the piston always stops before it reaches the end of its travel as the controller, using the draw-string input, stops the pump when it reaches the high or low limits.

There is manual control to allow one to make the panels go up and down without needing the Arduino controller to be working.  This manual control uses this
[manual-control pendant](https://github.com/robertbedichek/solartracker/blob/main/contactor_wiring_diagram.pdf).  The manual control directly drives the 12V inputs of the contactor, in parallel with the signals coming from the controller.

In order to make the controller work, I modified the [Ocean Controls circuit board](https://github.com/robertbedichek/solartracker/blob/main/KTA-223v3_sch.pdf).  I removed the four pull-up resistors (R16..R19) on the output of the otpo-isolators so that I could use more of the Arduino analog inputs.  I also used the built-in I2C interface in the [ATMega328P microcontroller](https://github.com/robertbedichek/solartracker/blob/main/Atmel-7810-Automotive-Microcontrollers-ATmega328P_Datasheet.pdf) for communication with an Adafruit LCD display and key buttons as well as a real time clock.  This required that I moved the control of the RS-485 transmit driver to another output.

## Current status

As of December 3, 2021, the project is still in my garage.  It needs a little soldering, a little coding, a weather-proof box for the electronics, and the mounting rails affixed to the movable frame.
 


