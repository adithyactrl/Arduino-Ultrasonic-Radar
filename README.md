# Arduino Ultrasonic Radar Scanner

An Arduino Uno-based scanning distance monitor using an HC-SR04 ultrasonic sensor mounted on an SG90 servo. The firmware sweeps the sensor through a 180° range, reports angle and distance readings, updates a 16×2 I²C LCD, and drives visual and audible proximity indicators.

A companion HTML dashboard reads the firmware's serial output through the browser Web Serial API and renders a radar-style view.

## Features

- 180° servo sweep (0° to 180° and back)
- HC-SR04 distance measurement
- 16×2 I²C LCD showing servo angle and distance
- Green LED and red LED status indication
- Buzzer proximity alert with different pulse rates
- Serial output in ANGLE,DISTANCE format
- Browser dashboard with live radar plot, recent detections, counters, and status panel

## Hardware

- Arduino Uno
- HC-SR04 ultrasonic sensor
- SG90 servo motor
- 16×2 I²C LCD (firmware address: 0x27)
- Red and green LEDs with current-limiting resistors
- Buzzer
- Breadboard, jumper wires, and USB cable
- Capacitor used in the hardware setup to reduce servo-related supply noise

## Pin connections

| Component | Arduino Uno pin |
|---|---:|
| HC-SR04 TRIG | D7 |
| HC-SR04 ECHO | D6 |
| Servo signal | D9 |
| Red LED | D5 |
| Green LED | D4 |
| Buzzer | D3 |
| LCD SDA | A4 |
| LCD SCL | A5 |

## Firmware behaviour

The main sketch is Distance.ino.

1. The servo moves from 0° to 180° and then returns to 0°.
2. At each angle, the HC-SR04 is triggered and the echo duration is converted to centimetres.
3. The LCD is refreshed with the current angle and distance.
4. The status outputs use these thresholds:

| Reading | Firmware response |
|---|---|
| No echo / timeout (-1), or above 50 cm | Green LED; buzzer off |
| 31–50 cm | Red LED and intermittent buzzer |
| 30 cm or less | Red LED and faster intermittent buzzer |

The no-echo case is currently treated as safe by the firmware. That is a design choice to review: a missing echo does not necessarily prove that the path is clear.

## Browser dashboard

The dashboard source is frontend/radar_live.html. It expects one CSV line per scan:

ANGLE,DISTANCE

The Arduino sketch sends this at 9600 baud. Open the dashboard in a Chromium-based browser with Web Serial support (Chrome or Edge), connect to the Arduino's serial port, and select 9600 baud. The dashboard visualizes the angle and distance stream; it does not replace the Arduino firmware.

## Repository structure

- Distance.ino — Arduino firmware
- frontend/radar_live.html — browser-based serial dashboard
- images/ — wiring and project images

## Learning outcomes

- Ultrasonic time-of-flight distance measurement
- Servo positioning and sweep control
- LCD and GPIO peripheral integration
- Serial data formatting and browser-side parsing
- Real-time sensor visualization

## Verification still to record

- [ ] Confirm the full sweep and return motion on the assembled setup.
- [ ] Record measured distance error at several known distances.
- [ ] Verify LED/buzzer transitions around 50 cm and 30 cm.
- [ ] Confirm stable serial streaming during a complete sweep.
- [ ] Add a clear photo/video of the physical build, if available.

Do not treat the dashboard's visual output as a calibrated radar or a 3D reconstruction; it plots the distance samples reported by the ultrasonic sensor.
