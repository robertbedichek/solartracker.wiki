
## System Description (circa April 2026)

```mermaid
flowchart LR
    MainPS[12VDC 5A supply] -- 12VDC --> Ard
    Mac[M3 Mac Mini] -- USB over CAT5 --> Ard[Arduino Redboard]
    Ard -- digital out --> SSR1[Motor SSR]
    Ard -- digital out --> SSR2[Solenoid SSR]
    DW[Draw-wire sensor] -- analog in --> Ard
    Shunt[Motor shunt sensor] -- analog in --> Ard
    Hall[Hall current sensor] -- analog in --> Ard
    SSR1 --> PS100[100A 12V supply] --> Motor[Hydraulic motor] --> Pump --> Piston[Cylinder]
    SSR2 --> PS5[5A 12V supply] --> Sol[Check valve solenoid]
    LS[Panel Upper Limit switch] -. normally-connected contacts .-> SSR1
    Mac -- ssh tunnel --> Server[bedichek.org telemetry]
```

This is the hydraulic part of the system (before installation).

 <img src="https://github.com/robertbedichek/solartracker/blob/main/hydraulic_motor_pump_in_garage.jpeg" border="10" alt="hydraulics" height=40% width=40%>

In this picture you can see the DC motor that turns the hydraulic pump.  This pump is connected to a hydraulic piston that drives the movable part of the system up.  A controller turns on the hydraulic pump to drive the panels up. The controller is an Arduino, the Sparkfun Redboard.

The controller has three analog inputs that measure in the range of zero to 5VDC:

 * A draw-wire sensor used to determine panel position
 * A shunt-type current sensor used to measure hydraulic motor current
 * A Hall effect current sensor that measures the current of one of the PV panels

The controller's power input is 240VAC as that is readily available where the controller is located and this posed no problem for the three switching power supplies that convert this power to 12VDC.
 
The controller has two digital outputs that each controls an SSR (solid state relay).  These relays gate 240VAC that is delivered to two power supplies.  The first is the motor power supply, which delivers 12VDC at up to 100A to the hydraulic motor.  The second is the solenoid power supply that delivers 12VDC at up to 5A to a solenoid that is fitted to a check valve.  When the hydraulic power supply's SSR is enabled by the Arduino, the 100A power supply is powered and the hydraulic motor drives the panels up.  When the solenoid's SSR is enabled, the solenoid's power supply is powered and the solenoid releases the check valve on the "extend" side of the hydraulic piston.  This allows the panels to slowly retract.

Here is the controller after being slid out from its enclosure:

<img width="1190" height="650" alt="image" src="https://github.com/user-attachments/assets/4d65f0e7-f987-4efc-b5f0-b5bfb6918c85" />

There is manual control to allow one to make the panels go up without needing the Arduino controller to be working.  This manual control uses this
[manual-control pendant](https://github.com/robertbedichek/solartracker/blob/main/contactor_wiring_diagram.pdf).  The manual control directly drives the SSR that gates power to the motor power supply, in parallel with the signals coming from the controller.

A limit switch that is normally-closed also gates power to the motor power supply SSR.  When the panels reach their highest position, the limit shown in the diagram also gates the signal to the SSR.  Neither the Arduino nor the manual controls can override this limit switch.

The Arduino controller is connected to an M3 Mac mini via USB extenders.  The USB extenders are connected to each other via CAT-5 cable (the same as Ethernet).  The Mac mini host runs the Arduino IDE and thus the Arduino can be reprogrammed in situ.  The Arduino also emits telemetry that the Mac mini parses and forwards to a web server (via an ssh tunnel) that allows viewing of [summary performance information](https://bedichek.org/home/).

[Click here to see the Arduino Sketch (the C source code) that has the controller's operational logic](https://github.com/robertbedichek/solartracker/blob/main/solartracker.ino)


