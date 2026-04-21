
It was important to me to be able to conveniently monitor the performance of this system.  To that end, every so often, the Arduino emits text over its USB serial link like this:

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

These lines of telemetry text are received by the Arduino's host computer, an Apple Mac mini.  See [`read_time_and_sensor_inputs_callback()` in solartracker.ino](https://github.com/robertbedichek/solartracker/blob/main/solartracker.ino) to see how these lines are generated

The Mac mini parses this output and forwards well-formed lines via ssh to bedichek.org where they are appended to a text file "solar tracker.txt".  This file is then reference by Javascript to generate [graphs](https://bedichek.org/home/).
