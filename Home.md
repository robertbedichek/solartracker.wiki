# Hydraulically-Operated Solar Tracker
## Overview

This system moves solar panels to keep them pointed at the sun.  The movable frame holding the panels is connected to a fixed frame through stainless steel hinges.  The fixed frame is bolted to the roof.  A hydraulic piston connects to the two frames and controls the angle formed between the frames.  

<img width="1323" alt="image" src="https://github.com/user-attachments/assets/c4991dd9-38ab-473d-b11d-bcb747e8859a" />

This shows the hydraulic piston extended and the Enphase IQ7 micro inverters on the back of the LG Neon panels.

<img width="855" alt="image" src="https://github.com/user-attachments/assets/c338e238-692d-427f-b30a-029c22a0dc4a" />

## System Description (circa April 2026)

This is hydraulic part of the system before installation.

 <img src="https://github.com/robertbedichek/solartracker/blob/main/hydraulic_motor_pump_in_garage.jpeg" border="10" alt="hydraulics" height=40% width=40%>

In this picture you can see the DC motor that turns the hydraulic pump.  This pump is connected to a hydraulic piston that drives the movable part of the system up.  A controller turns on the hydraulic pump to drive the panels up. The controller is an Arudino, the Sparkfun Redboard.

The controller has three analog inputs that measure in the range of zero to 5VDC:

 * A draw-wire sensor used to determine panel position
 * A shunt-type current sensor used to measure hydraulic motor current
 * A Hall effect current sensor that measures one of the PV panel's current

The controller has two digital outputs that each controls an SSR (solid state relay).  These relays gate 240VAC that is delivered to two power supplies.  The first is the motor power supply, which delivers 12VDC at up to 100A to the hydraulic motor.  The second is the solenoid power supply that delivers 12VDC at up to 5A to a solenoid that is fitted to a check valve.  When the hydraulic power supply's SSR is enabled by the Arduino, the 100A power supply is powered and the hydraulic motor drives the panels up.  When the solenoid's SSR is enabled, the solenoid's power supply is powered and the solenoid releases the check valve on the "extend" side of the hydraulic piston.  This allows the panels to slowly retract.

Here is the controller after being slid out from its enclosure:

<img width="1190" height="650" alt="image" src="https://github.com/user-attachments/assets/4d65f0e7-f987-4efc-b5f0-b5bfb6918c85" />

There is manual control to allow one to make the panels go up without needing the Arduino controller to be working.  This manual control uses this
[manual-control pendant](https://github.com/robertbedichek/solartracker/blob/main/contactor_wiring_diagram.pdf).  The manual control directly drives the SSR that gates power to the motor power supply, in parallel with the signals coming from the controller.

A limit switch that is normally-closed also gates power to the motor power supply SSR.  When the panels reach their highest position, the limit switch opens, the SSR is unpowered, and thus the motor power supply is unpowered.  Neither the Arduino nor the manual controls can override this limit switch.

The Arduino controller is connected to an M3 Mac mini via USB extenders.  The USB extenders are connected to each other via CAT-5 cable (the same as Ethernet).  The Mac mini host runs the Arudino IDE and thus the Arduino can be reprogrammed in situ.  The Arudino also emits telemetry that the Mac mini parses and sends on to a server that allows viewing of [summary performance information](https://bedichek.org/home/).

[Click here to see the Arduino Sketch (the C source code) that has the controller's operational logic](https://github.com/robertbedichek/solartracker/blob/main/solartracker.ino)

[[Solar Tracker History]]



