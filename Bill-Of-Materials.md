
Below is an informal "bill of materials" for this project.  I doubt anyone will want to replicate what I've built, this is more of project documentation for someone who seeks more specifics than what can be found elsewhere in this project wiki.

### Electronics ordered through Amazon:

#### Microcontroller
* (1) SparkFun Redboard Plus (Qwiic)
* (1) Gikfun Screw Shield Expansion Board for Arduino UNO R3 EK7007

#### Sensors
* (1) CALT 1000mm Draw Wire Encoder Sensor 0-5V Analog Output
* (1) WitMotion HWT905-RS485 inclinometer (ordered October 2026 to replace the draw-wire sensor; see [[Contemplated Improvements]])
* (1) 7.5 milli-ohm current shunt capable of dissipating heat from passing 100A for a few seconds (75 watts) (source not recorded)
* (1) Hall Effect Current Transducer QNHCK2-16 DC 10A 2.5V 2V ct clamp Current Transformer Split core Current Sensor (10A,2.5V 2V)

#### Signal Conditioning
* (3) 1k resistors (for low-pass signal filters on analog inputs)
* (3) 100 nF ceramic (low ESR) capacitors (for low-pass signal filters on analog inputs)

#### Power Switching
* (1) HiLetgo SSR-25DA 25A 250V Solid State Relay Module
* (1) HiLetgo SSR-40DA 40A 250V Solid State Relay Module

#### Power Supplies
* (2) ALITOVE 12V 5A 60W Power Supply Adapter Universal Regulated Switching Transformer
* (1) 12V 100A 1200W DC Switching Power Supply Adapter PSU AC-DC 12V

#### Connectivity
* (1) DriverGenius NT50 USB 2.0 Ethernet Extender Over Cat5e/Cat6/CAT7 - USB Network RJ45 Extender

#### Misc
* (1) Miniature toggle switch (controls power to the controller, eases maintenance)

#### Wiring
* TUOFENG 24 awg Wire Solid Core Hookup Wires-6 Different Colored Jumper Wire 
* TUOFENG 18 awg Solid Wire-18 Gauge Tinned Copper Wire, PVC (OD: 1.88 mm) -6 Different Colored
* (1) MILAPEAK Terminal Block and Strip - 8 Positions Dual Row 600V 15A Screw Terminal Strip Blocks with Cover

### Hydraulics

I ordered these from Surplus Center; they are the hydraulic components that drive the panels up (via the pump) and hold them in position (via the check valve and solenoid).

Ordered 2009 (and still in use):

| Qty | Part # | Description | Price |
|---|---|---|---|
|   1 | 9-7550     |           12 VDC 1.0 GPM 2000 PSI ACK            |    219.95     |                                              
|   1 | 9-7550-H   |           HANDHELD REMOTE FOR 9-75               |     24.95     |                                             
|   4 | 9-6405-4-4 |           SAE 4M x 1/4 NPTF ADAPTE               |      8.76     |                                              
|   2 | 916-1448   |           1/4" X 48" 1/4 NPTM X 1/I HYD HOSE     |     17.20     |                                              
|   1 | 21-1608-CO |           1500 PSI 4.5 LM DRY GAUG               |     18.95     |                                              
|   1 | 9-7258-14  |           1.5X14X1 DA HYD CYL SWIV               |    105.95     |                                              
|   1 | 9-6900-6-4 |           SAE 6M x 1/4 NPTF SWIVEL               |      1.69     |                                              
|   1 | 9-6901-6-4 |           SAE 6M x 1/4 NPTF 90 SWI               |      3.09     |                                              
|   1 | 916-1460   |           1/4" X 60" 1/4 NPTM X 1/I HYD HOSE     |      9.85     |                                              

Ordered 2021:

| Qty | Part # | Description | Price |
|---|---|---|---|
|   2 | 9-6901-8-4      |      SAE 8M x 1/4 NPTF 90 SWIVEL            |     10.00                              |
|   2 | 9-6405-8-4      |      SAE 8M x 1/4 NPTF ADAPTER              |     5.60                               |
|   2 | 9-5406-6-4      |      3/8 NPT TO 1/4 NPT BUSHING             |     2.30                               |
|   1 | 9-5112-NC       |      HYDRA FORCE 12 VDC N.C. SOLENOID VALVE |     65.95                              |
|   1 | 6352012         |      HYDRA FORCE 12 VDC COIL (WIRE LEADS)   |     0.00 (included)|
|   1 | 9-7024280       |      HYDRA FORCE SAE 8 ORING BODY           |     0.00 (included)|
|   1 | 9-SV10-22-0-N-00|      HYDRA FORCE N.C. CARTRIDGE             |     0.00 (included)|


### Power Production

* (4) LG Solar - LG-425QAK-A6 > 425 Watt NeON R Prime Solar Panel, Cello technology - All Black (EcoDirect)
* (4) Enphase IQ7A Micro Inverter (Tandem Solar Systems)
* (1) Enphase IQ Envoy (Tandem Solar Systems) (shared with other IQ7As that are fixed)

### Host Computing
* (1) Apple M3 Mac mini (Apple Inc) (does many things besides receiving telemetry from Arduinos)
* (1) Virtual machine in DigitalOcean to host web server, store historical data, etc.

### Mechanical Structure

* 1"x1"x0.125" square tubular aluminum (local metal supply house)
* 2"x1"x0.125" rectangular tubular aluminum (local metal supply house)
* (4) stainless steel hinges (Ace hardware)
* stainless steel bolts, washers, and nuts
* Roof jacks for attaching stationary part of frame to the roof
* Aluminum solar panel mounting rails (recycled from someone else's project)
* brackets to clamp solar panels to aluminum rails (ditto)
* 1/4" Plexiglass, for controller enclosure (Port Plastics in San Jose)
