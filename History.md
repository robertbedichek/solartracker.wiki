

### 2009-2020: Original Mac-Controlled Tracker

In 2009 I had a new MIG (Metal Inert Gas) welder, was installing some solar panels, and had never done anything with hydraulics.  To have some fun building something that would teach me about hydraulics and to develop my welding skills, I built a solar tracker with aluminum rectangular tubing, a hydraulic pump, and a hydraulic piston.  A Mac mini controlled it, using cron scripts driving Phidgets relay boards.  That worked for a few years, but in time the panels would not stay up.  I suspect that as the piston and the pump aged, hydraulic fluid leaked past the piston or the pump, allowing the weight of the panels to compress the hydraulic piston.  This usually took several hours.

### 2021-2023: First Arduino Rebuild (KTA-223 + Lithium Battery)

In 2021, I resolved to reengineer the system to solve the problem of the panels not staying up and to make it independent of an external system like the Mac.  The Mac had been rock solid in its control of this and many other things, but I wanted the system to operate even if all data connections were severed.  I also had a box of Arduinos and thought that an Arduino was a good match for the problem, not too powerful, complex, nor was it power hungry.  I picked the Ocean Controls KTA-223v3, which I had purchased ten years prior but had never used.  I had never built a lithium-ion pack and I had 100 18650s that I had bought two years prior, so I built a pack using a spot welder that I jointly own with another builder.  And although I had used git for years at work, I had never made significant use of GitHub, so that was another opportunity to do things in a more modern and maintainable way.  I used TaskScheduler, a lightweight cooperative task scheduler and found it made my code much easier to understand and debug.


Here are pictures of a 2021 version of the controller with a battery pack, contactor, and other electronics on a work bench:

<img src="https://github.com/robertbedichek/solartracker/blob/main/solar_tracker_controller_on_bench_close_up_nov15_2021.jpg" border="10" alt="controller" height=60% width=60%>

<img width="768" height="1024" alt="F8301E19-398C-46C2-A69F-4007305D29D6_1_105_c" src="https://github.com/user-attachments/assets/25ebd6b8-d5e8-47cf-bc20-4a4ed4076f8c">

This version of the controller also used a 500A contactor (common name for a relay that switches large currents) to control the polarity of the power delivered to the hydraulic motor.  In one polarity, the pump would extend the panels and in the other, the panels would retract.  


A contactor routed DC from the battery to the motor.  Here is the contactor:

[Contactor](https://github.com/robertbedichek/solartracker/blob/main/12%20Volt%20DC%20Reversing%20Solenoid%20For%20Permanent%20Magnet%20Motors%20J%26N%20Electric%20LRW6000%20%7C%20DC%20Relays%20Contactors%20%26%20Solenoids%20%7C%20Re.pdf)

When still trying to make the 2021 design with the battery work, I initially used 4V instead of the nominal working voltage of 12 volts for the pump's motor as I wanted the panels to go up and down more smoothly and quietly than they did when I used 12 volts.  However, I found that 4V was not enough some days, so I rebuilt the battery to deliver 8V.

The controller took in a number of inputs:

* Panel position, via a [draw-wire position sensor](https://github.com/robertbedichek/solartracker/blob/main/draw_wire_sensor_1.png),   [draw-wire page 2](https://github.com/robertbedichek/solartracker/blob/main/draw_wire_sensor_2.png) that generated a DC voltage in the range of zero to five volts.
* Sun angle sensor, which is a pair of tiny solar panels that each generated DC voltages in the range of zero to five volts.
* System voltage, in the range of 8..13V
* Battery pack temperature using this [temperature sensor](https://learn.adafruit.com/tmp36-temperature-sensor)
* [Wind speed sensor](https://github.com/robertbedichek/solartracker/blob/main/anemometer.pdf), which generated a DC voltage in the range of 0.4 to 2 volts.
* [Motor current sensor](https://github.com/robertbedichek/solartracker/blob/main/DC%20Voltage%20and%20Current%20Sense%20PCB%20with%20Analog%20Output.pdf), which is in the range of zero to 90 amps

All of these values were encoded as DC voltages that were fed to Arduino A/D inputs.  This was the [Arduino controller, the model KTA-223v3 from Ocean Controls](https://github.com/robertbedichek/solartracker/blob/main/KTA-223%20Manual%20v15.pdf)

The power came from a tapped asymmetrical 3S lithium-ion pack built with 28 [LG 18650 cells](https://github.com/robertbedichek/solartracker/blob/main/LG_18650_specification.pdf).  The first stage had 20 cells in parallel and the second and third stages had four cells in parallel each.  The first stage generated the 4V power for the hydraulic motor.  The combination of all three stages generated the 12 volts used by everything else (the Arduino, the contactor's control inputs, wind speed sensor, etc.). A [BMS](https://github.com/robertbedichek/solartracker/blob/main/BMS_image1.png),  [BMS-page2](https://github.com/robertbedichek/solartracker/blob/main/BMS_image2.png) controlled and protected the battery pack.  Each of the LG cells could deliver 10 amps, so the peak current of the 4V tap was 200 amps and the peak of the 12V tap was 40 amps.  I had measured currents as high as 70 amps on the 4V line.  This happened when the hydraulic piston reached the end of its travel in either direction.  In normal operation, the piston stopped before it reached the end of its travel as the controller, using the draw-wire input, stopped the pump when it reached the high or low limits.  When I rebuilt the pack to deliver 8V at high current, I added 16 more 18650 cells to the second stage, so that the first and second stage had 20 cells each.

I modified the [Ocean Controls circuit board](https://github.com/robertbedichek/solartracker/blob/main/KTA-223v3_sch.pdf).  I removed the four pull-up resistors (R16..R19) on the output of the opto-isolators so that I could use more of the Arduino analog inputs.  I also used the built-in I2C interface in the [ATMega328P microcontroller](https://github.com/robertbedichek/solartracker/blob/main/Atmel-7810-Automotive-Microcontrollers-ATmega328P_Datasheet.pdf) for communication with an Adafruit LCD display and key buttons as well as a real time clock.  This required that I moved the control of the RS-485 transmit driver to another output.

### 2022-2025: SparkFun RedBoard Plus + 100A Supply

The battery pack proved problematic, so I removed it and substituted the 100A power supply in late 2022.  This change made the controller and its software simpler; I no longer had to worry about thermal runaway in the battery, keeping the battery charge-balanced, measuring its temperature, etc.  

I had to keep modifying the KTA-223v3 to fix original design issues and to adapt it to my needs.  Eventually, I switched to the SparkFun RedBoard.

<img width="978" height="740" alt="image" src="https://github.com/user-attachments/assets/fa7786f4-1b97-4b5f-902b-b494cb96f019" />

I added a relay board and a display board, both connected via Qwiic.  The relay board controlled the two sides of the big contactor as well as the solenoid power supply.  I designed a circuit board using KiCad that is an Arduino "shield" -- it mates with the vertical pins of the Arduino.  This board routed signals to connectors for the various sensors and relays.  PCBway fabricated the board.  It was the first time I had designed a printed circuit board in 30 years.  I found KiCad to be an excellent tool and PCBway to be an excellent vendor.  Here is the schematic for that circuit board:

<img width="1219" height="854" alt="image" src="https://github.com/user-attachments/assets/ae0ddb85-37f2-417c-8171-879a71e00c8b" />


In 2022 I 3D-printed a base for the controller, the motor power supply SSR, and the display.  I still use that base, though with the display and Qwiic boards gone, the remaining components could be simply screwed to the wood base. 

### Late 2025: Contactor Failure and Simplification

The 500A contactor failed in late 2025 and I decided to simplify the design by connecting the 100A power supply directly to the motor.  The idea was to simplify the design and this worked.  I no longer needed the contactor, so didn't have to worry about another one failing.  It also meant that I didn't need two low-current relays to control the contactor and I didn't need the Arduino code to control those relays.  Instead I just turned on the big motor power supply when I wanted the panels to go up and the small solenoid supply when I wanted the panels to gently retract (letting gravity do the work).  Another thing the Qwiic relay board did was to control the solenoid power supply.  After removing the unreliable Qwiic relay board, I used another SSR to control the solenoid power supply.  

I also eliminated the display board as it was unreliable.  The anemometer was also unreliable and so I eliminated it. This and other simplifications meant that I had less need for the custom circuit board that I had designed. Eliminating that circuit board meant that I could see and probe the Arduino more easily. 

As there is now no local LCD display I use Remote Desktop running on a Mac Book Air to attach to the Mac mini.  This allows me to upload new sketches and see console output via the Arduino IDE.

