
This page collects planned improvements to the system. Some are software-only and I intend to do this year; others are hardware changes that would require another rebuild. None are urgent; the current system operates reliably.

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


