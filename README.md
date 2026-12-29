# Omnidirectional Tangram Robot

**Fall 2025 · First semester of freshman year at UIUC**

An Xbox controller lets an operator drive the robot in any direction to move oversized tangram pieces. I worked on the internal wiring as part of the VEX Robotics Mechanical R&D team at UIUC.

**Sam Bajracharya** · ME 199 · Tangram subteam led by Josh Kim

[Read the original ME 199 report](<ME 199 Final Report.pdf>)

## Wiring cleanup

The original layout showed several places where we could shorten or combine wire runs. After learning to solder, I helped rework the connections inside the chassis to free up space. The interior photo shows the work in progress. We continued trimming and soldering after it was taken.

| My first soldered wire | Inside the chassis during cleanup |
| --- | --- |
| <img src="images/first-solder.png" width="250" alt="Hand holding the first soldered wire"> | <img src="images/robot-interior.jpg" width="250" alt="Wiring inside the robot frame"> |

### Original wiring diagram

![Original robot wiring](images/original-wiring.png)

## Proposed power circuit

Our team drew a revised circuit in Fritzing with a power switch and a fuse near the battery. The design goal was to interrupt excessive current during a fault and minimize the length of unprotected wiring between the battery and fuse.

![Proposed fuse and switch schematic in Fritzing](images/proposed-wiring.jpg)

At the time of the report, installation was planned for the following semester. The report includes the schematic screenshot without an editable Fritzing file, firmware, or test results.
