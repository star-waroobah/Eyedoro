## EyeDoro!

[![View PCB on KiCanvas](https://hack.club/pcb-badge)](https://kicanvas.org/?repo=https://github.com/<OWNER>/<REPOSITORY>/tree/main/pcb)
<img width="1300" height="762" alt="Screenshot 2026-12-18 163250" src="https://github.com/user-attachments/assets/f129d3c8-29fd-4bdd-904f-539b096953d2" />


Eyedoro is a desk buddy with two robot eyes that works as a Pomodoro study timer. Press the button to start a 25 minute work session. While you work, the eyes look around as if they are watching over you. When time is up, a beep plays and the eyes fall asleep for a 5 minute break, then a lower beep wakes them up.

I made Eyedoro because I wanted a study timer that felt more like a little desk companion instead of just another boring countdown. Sometimes it's hard to stay focused while studying, so I thought having a pair of animated robot eyes watching over my desk would make studying a little more fun.
For Hack Club Half Life Week 4, I wanted to experiment with LED displays. I also wanted to learn more about programming microcontrollers, working 
with buttons and buzzers, and making different components work together.

### How It Works
- **Study Mode (25 Minutes):** Press the button to start a study session. The robot's eyes randomly look left, right, up, and down while occasionally blinking.
- **Break Mode (5 Minutes):** When the study session ends, the buzzer plays a high-pitched alert and the eyes close to sleep.
- **Wake-Up Alert:** After the break ends, a lower-pitched beep plays and the robot wakes up, ready for another study session.
- **Pause/Resume:** Press the button during a session to pause the timer, and press it again to resume.

A Seeed XIAO RP2040 drives the two robot eyes over SPI. [Option A: Each eye is a single 8x8 MAX7219 module, chained one after the other.] [Option B: The eyes are two of the four blocks on one 4-in-1 MAX7219 module.] A 74AHCT125 level shifter turns the XIAO's 3.3 V signals into the 5 V signals the MAX7219 needs. A button starts and pauses the timer, and a passive buzzer plays the alerts.

### Technical Details
- **Microcontroller:** Seeed Studio XIAO RP2040
- **1 × 4-in-1 MAX7219 module (2 of 4 blocks used)- **Communication:** SPI
- **Level Shifter:** 74AHCT125 (3.3V to 5V)
- **Input:** Push Button
- **Audio:** Passive Buzzer
- **Programming Language:** Arduino C++
- **Timer:** `millis()`-based countdown
- **Sound Generation:** `tone()` function

The XIAO RP2040 sits at the edge of the PCB so its USB-C port hangs out past the board. That way a cable plugs in directly without the board getting in the way. The 3D view below shows this. The display connector (J1) is a 5-pin socket for the MAX7219 module's input (VCC, GND, DIN, CS, CLK).

## PCB
<img width="1190" height="767" alt="Screenshot 2026-12-18 163228" src="https://github.com/user-attachments/assets/e1263574-5504-4ca4-bbfe-10934af251ce" />


## Schematic
![Schematic](assets/schematic.png)

## 3D view
<img width="1300" height="762" alt="Screenshot 2026-12-18 163250" src="https://github.com/user-attachments/assets/d0ae0562-661f-4b4f-bacd-fee4f1691d11" />
<img width="1387" height="822" alt="Screenshot 2026-12-18 201400" src="https://github.com/user-attachments/assets/33241f59-e362-40c2-8214-1203c27189dd" />


## Bill of materials
| Item | Qty | Supplier | Cost/Item | Total Cost |
|---|---:|---|---:|---:|
| XIAO RP2040 (U1) | 1 | AliExpress | $7.60 | $7.60 |
| MAX7219 8x8 LED Matrix | 1 | Daraz | $5.08 | $5.08 |
| 5-Pin Header Connector (J1) | 1 | ElectronicsHub | $0.04 | $0.04 |
| PCB | 1 | JLCPCB | $2.00 | $2.00 |
| Passive Buzzer, 2-pin | 1 | Daraz | $1.95 | $1.95 |
| SN74AHCT125DR SOIC-14 | 1 | Daraz | $4.24 | $4.24 |
| **Estimated Total Shipping** |  |  |  | **$12.09** |

## Firmware

The firmware for **Eyedoro** is written in **Arduino C++** and designed to run on the **Seeed Studio XIAO RP2040**.
It uses the **MD_MAX72XX** library and RobotEyes animations to control two MAX7219 8×8 LED matrix displays.

### Firmware Files
| File | Description |
|------|-------------|
| `Eyedoro.ino` | Main Arduino sketch containing the Pomodoro timer, button controls, and buzzer alerts. |
| `MD_RobotEyes.cpp` | Handles the robot eye animations. |
| `MD_RobotEyes.h` | Contains the eye animation class definitions. |
| `MD_RobotEyes_Data.h` | Stores the eye graphics and animation sequences. |

The firmware has been written and reviewed, but it has not yet been tested on the physical hardware. Final compilation, uploading, and hardware testing are still pending.

## Credits
A big thanks to the following projects and communities that helped in making Eyedoro!

- **[Hack Club Half Life](https://halflife.hackclub.com/)** – For organizing the hardware challenge and inspiring me to build something creative using LED displays.
- **[MajicDesigns – MD_MAX72XX](https://github.com/MajicDesigns/MD_MAX72XX)** – For the LED matrix library and original RobotEyes animation example that I used as a starting point.


## Status
Designed in week 4 of Half Life. The build is planned for week 9.
