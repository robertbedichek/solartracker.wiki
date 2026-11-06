
This page collects planned improvements to the system. Some are software-only and I intend to do this year; others are hardware changes that would require another rebuild. None are urgent; the current system operates reliably.

### Controller replacement (parts ordered October 2026)

I plan to replace the Arduino with the same Waveshare ESP32-S3-POE-ETH-8DI-8DO board and Waveshare Modbus RTU Analog Input 8CH module that now run the pool pump controller (see the poolpumpcontrol wiki). It would have a static address of 192.168.1.8, be powered over Ethernet from the data closet's PoE switch, and send telemetry straight to bedichek.org.

#### Panel position: inclinometer instead of the draw-wire sensor

The draw-wire sensor is noisy, and its string and spring are exposed to rain. I ordered a **WitMotion HWT905-RS485** (Amazon B07W6FFH6D) to replace it. It bolts to the movable frame and measures the panel's tilt directly, with no moving parts and no line of sight to keep clear. Because it measures acceleration and rotation rate as well as angle, it can also sense the panels shaking in the wind, which could trigger a wind-stow mode. I'll log that motion over a few windy days before letting it lower the panels.

| | |
|---|---|
| Sensor | Murata SCA3300 accelerometer, gyroscope, magnetometer; IP68 aluminum housing; 1 m cable |
| Power | 5-36 VDC (runs from the controller's 12 V) |
| Interface | RS485, Modbus RTU, polled only (function 03 reads, 06 writes); 8 data bits, no parity, 1 stop bit; 9600 baud by default |
| Bus | Shares the RS485 pair with the analog module (address 1). The sensor's default address is 0x50 (settable 0x01-0x7F); A to A, B to B |
| Angles | Registers 0x3D-0x3F: roll, pitch, yaw, 16-bit, value/32768 x 180 degrees; 0x40 is the temperature in hundredths of a degree C (checked against the accelerometer on the bench, 2026-11-05; the 32-bit layout we had here first was wrong for this unit) |
| Acceleration | Registers 0x34-0x36: value/32768 x 16 g |
| Rotation rate | Registers 0x37-0x39: value/32768 x 2000 deg/s |
| Internal filter | BANDWIDTH register 0x1F: 256, 188, 98, 42, 20 (default), 10 or 5 Hz |
| Changing settings | Write 0xB588 to KEY (0x69) to unlock, write the setting, then 0x0000 to SAVE (0x00), all within 10 seconds |

One read of registers 0x34-0x42 returns acceleration, rotation rate and angle together, about 50 ms at 9600 baud, which leaves room to poll both devices about 10 times a second. The controller must leave a gap of at least 4 ms (3.5 characters) before each request: with the inclinometer's request sent right after the analog module's reply, it answered only 5 of 99 (bench, 2026-11-05). The protocol is WitMotion's "High-Precision Sensor Modbus Protocol".

The plan is to try it on the bench with the spare controller first: check that both devices answer on the shared bus, compare its angle against a level, and see what shaking looks like in the rotation rate. Then it goes on the frame, with its measuring axis lined up with the hinges and the cable run along the frame with a drip loop.

### Software 

* A mechanism to allow me to adjust operating mode and panel position from my iPhone.

* A mechanism to infer the season and time of day from the panel current.  The current implementation depends on the host resetting its time of day and date.  If the controller is reset and the Mac mini is not running the right daemon, the system likely won't work because of the time-of-day gates in the code currently.

* Periodic camera images posted to the system's web page

### Documentation

* Add software documentation page to the project wiki

* Add AI page that describes how AI agents helped me

### Hardware 

* Noise filters to all three analog inputs with a 1k ohm series resistor and a 100nF ceramic (low ESR) parallel capacitor.

* Rewire the sensors to use shielded signal wire where the shield conductor is grounded at the controller.

* Change the shunt resistor for another Hall effect sensor (avoiding the possibility of overheating the shunt).

* Add a fuse for the 240VAC input.

* A new PCB that sits underneath, rather than on top, of the Arduino.  It would contain:

** pads for connectors for 12VDC power, sensors.
** the analog noise filters.
** footprints and bolt holes for the SSRs, routing of the low voltage control signals to the SSRs.  The high voltage section of the SSRs would still be wired as they are now, with insulated wires.

* Hydraulic metering valve between the "extend" and "retract" sides of the pump so that the panels fall more quickly when the check valve is opened.


