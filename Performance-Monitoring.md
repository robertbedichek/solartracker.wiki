
It was important to me to be able to conveniently monitor the performance of this system.  This section describes how that is done, from the Arduino controller to the web server.  Every so often, the Arduino emits text over its USB serial link like this:

```
# Date     Time     Md Pos  Amps UpL Dnl GUp GDn Sol Mot PV Amps
2026-04-21 14:25:15 1  301    0   1   0   0   0   0   0   0.9
2026-04-21 14:28:16 1  300    0   1   0   0   0   0   0   1.0
2026-04-21 14:31:17 1  300    0   1   0   0   0   0   0   1.2
2026-04-21 14:34:18 1  299    0   1   0   0   0   0   0   1.4
2026-04-21 14:37:19 1  299    0   1   0   0   0   0   0   1.4
2026-04-21 14:40:20 1  298    0   1   0   0   0   0   0   1.7
2026-04-21 14:43:21 1  298    0   1   0   0   0   0   0   1.9
2026-04-21 14:46:22 1  297    0   1   0   0   0   0   0   1.4
2026-04-21 14:49:23 1  296    0   1   0   0   0   0   0   0.9
2026-04-21 14:52:24 1  296    0   1   0   0   0   0   0   0.9
2026-04-21 14:55:25 1  295    0   1   0   0   0   0   0   1.0
2026-04-21 14:58:26 1  295    0   1   0   0   0   0   0   1.2
2026-04-21 15:01:27 1  294    0   1   0   0   0   0   0   1.5
# lift
2026-04-21 15:03:56 1  296   64   1   0   1   0   0   1   1.8
2026-04-21 15:03:56 1  303   50   1   0   1   0   0   1   1.7
2026-04-21 15:03:56 1  312   52   1   0   1   0   0   1   1.7
2026-04-21 15:03:56 1  318   59   1   0   1   0   0   1   1.7
# stop_driving_panels() secs=: 0, why=upper limit reached
2026-04-21 15:03:57 1  327    0   1   0   0   0   0   0   1.7
```

The first two fields are the date and time of the sample.  Next is the operating mode of the tracker (0 for "no panel movement" and 1 for "normal tracking").  The next two fields are the panel position and the number of amps the motor is consuming (if it is on).  The panel position is a raw ADC value and thus unit-less. The position values range from about 50 at the lowest position to about 350 at the highest position.  The next six fields are booleans: panels-at-upper-limit, panels-at-lower-limit, panels-going-up, panels-going-down, solenoid-on, motor-on.  The last field is the DC current of one of the panels.

In the example above, we can see that the panel position drifted down from 301 to 294 over 36 minutes, a lift event triggered, position jumps to 327, the controller stops because upper limit was reached. 

These lines of telemetry text are received by the Arduino's host computer, an Apple Mac mini.  This is the Python script that runs on the Mac mini which receives the telemetry: [gobble_solartracker.py](https://github.com/robertbedichek/solartracker/blob/main/gobble_solartracker.py).  This script parses the telemetry and forwards well-formed lines (ones with the right number of fields and valid date and time fields) via ssh to bedichek.org where they are appended to a text file "solartracker.txt".  See the Arduino-side code that generates the telemetry here: [`read_time_and_sensor_inputs_callback()` in solartracker.ino](https://github.com/robertbedichek/solartracker/blob/main/solartracker.ino) to see how these lines are generated.

The web-server side file, solartracker.txt, is then referenced by Javascript to generate [graphs](https://bedichek.org/home/).  If the Mac mini receives a telemetry line with a date and time that is not within a few seconds of the current date and time, it sends messages to the Arduino to reset the date and time via their USB serial connection.

Lines that start with a hash mark (e.g., "# lift") are comments helpful to the reader of the raw telemetry file, but are treated as comments by the JavaScript that creates the graphs.
