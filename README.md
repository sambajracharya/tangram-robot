# Omnidirectional Tangram Robot

**Fall 2025 · First semester of freshman year at UIUC**

**Sam Bajracharya** · ME 199 · VEX Robotics Mechanical R&D · Tangram subteam led by Josh Kim

Our robot uses an Xbox controller to move oversized tangram pieces. Its omnidirectional drive lets the operator slide sideways to line up with a piece while keeping the chassis pointed in the same direction.

I helped shorten and solder wiring inside the chassis. Our team also drew a revised power circuit in Fritzing with a battery-side fuse and a manual power switch. We completed the wiring cleanup in Fall 2025 and planned the power circuit installation for the following semester.

## How the six motors are wired

The original diagram shows a Raspberry Pi 4 Model B connected to three L298N dual H-bridge motor drivers. Each driver controls two DC motors. The Pi sends low-current control signals through its GPIO pins, and the drivers switch power from the 12 V supplies to the motors.

![Original wiring diagram showing the Raspberry Pi, three L298N drivers, six DC motors and three 12 V supplies](images/original-wiring.png)

### Tracing one motor pair

Motor Driver 1 shows the pattern repeated across all three boards.

| Channel | Enable pin | Direction inputs | Driver outputs | Motor |
| --- | --- | --- | --- | --- |
| A | ENA | IN1, IN2 | OUT1, OUT2 | 1.1 |
| B | ENB | IN3, IN4 | OUT3, OUT4 | 1.2 |

With channel A enabled, setting IN1 high and IN2 low applies one polarity across Motor 1.1. Swapping those input levels reverses the polarity, so the motor turns the other way. Channel B has its own inputs, which lets Motor 1.2 turn independently.

That adds up to **18 control connections** across the three drivers, before counting the motor leads and power wiring. The diagram also shows a common ground, which gives the Pi and the drivers a shared reference for interpreting high and low signals.

## Reworking the wiring inside the chassis

The schematic separates the three driver circuits neatly. Inside the robot, the wires converge around the electronics in the center of the frame. Extra length from several runs can form a bundle that covers the boards and makes individual connections hard to follow.

I learned to solder on a single wire before working on the robot. We used the original diagram to identify runs we could shorten or combine, then trimmed excess wire and soldered the connections in stages. The goal was to free up space while preserving the individual control paths to each motor driver.

| My first soldered wire | Chassis during the wiring cleanup |
| --- | --- |
| <img src="images/first-solder.png" width="250" alt="My first soldered wire"> | <img src="images/robot-interior.jpg" width="250" alt="Motor wiring converging at the boards inside the chassis"> |

The chassis photo shows an intermediate stage. We shortened and soldered additional runs after this photo to open up more space around the boards.

## Proposed power circuit

In Fritzing, we added two components to the battery supply path. Each addresses a different situation.

| Component | Purpose |
| --- | --- |
| Fuse near the battery | Interrupts the circuit if current exceeds the fuse’s time–current limits, such as during a short circuit. |
| Manual power switch | Lets the operator disconnect the supply during normal operation without unplugging the battery. |

![Fritzing schematic of the proposed power circuit with a fuse and switch](images/proposed-wiring.jpg)

**Why fuse placement matters.** If a battery lead shorts to the return path before it reaches the fuse, the fault current bypasses the fuse entirely. Placing the fuse close to the battery reduces the length of wire exposed to that risk.

Fuse sizing also matters. A motor can briefly draw extra current as it starts. A suitable fuse needs to tolerate that short surge while still protecting the wiring during a sustained overload.

[Motor driver reference · STMicroelectronics L298 datasheet, Table 5](https://www.st.com/resource/en/datasheet/l298.pdf)
