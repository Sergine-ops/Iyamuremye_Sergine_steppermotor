Stepper Motor Control – 28BYJ-48 + ULN2003

Overview

This project drives a 28BYJ-48 stepper motor via the ULN2003 driver using an Arduino. It accepts simple serial commands like `rotate 90` or `rotate -180` to move the motor by a specified angle.

Features

- Angle-based commands over Serial (degrees, positive or negative)
- Direction handled automatically from the angle sign
- Configurable RPM and steps-per-revolution

Hardware

- Arduino Uno (or compatible)
- 28BYJ-48 stepper motor
- ULN2003 driver board
- Jumper wires, USB cable

Wiring

ULN2003 Pin	Arduino Pin
IN1	8
IN2	9
IN3	10
IN4	11
VCC	5V
GND	GND

Quick Start

1. Install Arduino IDE (`https://www.arduino.cc/en/software`).
2. Connect the motor to ULN2003 and wire ULN2003 to Arduino as above.
3. Open `Stepper.ino` in Arduino IDE.
4. Select your board and COM port, then Verify and Upload.
5. Open Serial Monitor (9600 baud, line ending: Newline).

Commands

```
rotate 90      // 90° clockwise
rotate -180    // 180° counterclockwise
rotate 360     // one full revolution
```

Configuration

- Steps per revolution: default 2048 for 28BYJ-48 with gearbox. Adjust in `Stepper.ino` if your motor overshoots/undershoots.
- Speed (RPM): increase/decrease in `Stepper.ino` based on load and reliability.

Troubleshooting

- No movement: confirm 5V and GND, correct COM port, and 9600 baud.
- Wrong direction or chattering: verify IN1–IN4 pins (8,9,10,11) match wiring.
- Missed steps at high speed: reduce RPM or mechanical load.

Safety

- Do not hold the shaft while energized.
- Use a stable 5V supply for the ULN2003.
- Disconnect power before rewiring.

License

MIT (or your preferred license)


