---
title: "ArcLoom"
author: "I AM LITREALLY FBI"
description: "A modular CAN-based motorcycle wiring harness"
created_at: "2026-11-13"
---

These entries were reconstructed from my Fallen journals. Dates are the dates displayed on Fallen; durations are the displayed rounded values. Original entries contain the screenshots and Slack links.

# 2026-11-19: AL Core and AL Output routing

**Total time spent: 1.8h**

I wired AL Core, the board that connects the CAN system to a laptop for customization. It includes USB ESD and power protection. I also routed AL Output and used copper fills for the power outputs; the current capability still needs to be checked.

[Timelapse](https://lapse.hackclub.com/timelapse/JnyF906xlB1h) · [Original journal and screenshots](https://fallen.hackclub.com/projects/prj_vAVFYd#journal-jrn_R0H5nm)

# 2026-11-19: AL Power layout

**Total time spent: 1.2h**

I worked on the AL Power PCB, separating the CAN and STM32 sections from the power supply. I routed the fuses to the output pads with clearance and wider tracks, and routed ADC lines separately. I also made the board artwork using my own software and checked the render. Track sizing may change after feedback.

[Timelapse](https://lapse.hackclub.com/timelapse/zCoOyBfNN2-G) · [Original journal and screenshots](https://fallen.hackclub.com/projects/prj_vAVFYd#journal-jrn_zeHM7L)

# 2026-11-18: Placement and power routing

**Total time spent: 1h**

I placed the components, keeping the ESP32-S3 away from the larger power paths and leaving the area behind its antenna clear of ground copper. I connected the STM32 to the ESP32 and CAN transceiver, routed the protected input to the buck converter, and distributed the 5 V and 3.3 V supplies. I also checked the PCB renders and artwork. The recording was paused for part of this session; the logged time was one hour.

[Timelapse](https://lapse.hackclub.com/timelapse/hQIH-VPZreIT) · [Original journal and screenshots](https://fallen.hackclub.com/projects/prj_vAVFYd#journal-jrn_jAHWd8)

# 2026-11-18: Module schematics and power circuits

**Total time spent: 4h**

I worked on the switch, accessory, main harness, AL Link, AL Output and power circuits. I added two fused accessory loads, the CAN and USB interface, the ESP32-S3 wireless interface, and six output channels for indicators, headlights, horn and an auxiliary output. The power section divides the battery supply into fused feeds and includes battery monitoring and a current-sense shunt. The original note says 5 ohm for the shunt; that value needs verification against the design. The hardest part was selecting the fuses, MOSFETs and diodes for AL Power and AL Output; I checked the datasheets and app notes for each part before choosing.

[Original journal and screenshots](https://fallen.hackclub.com/projects/prj_vAVFYd#journal-jrn_6YHJdL)

# 2026-11-17: AL Switch front junction

**Total time spent: 0.5h**

I finished wiring the AL Switch front junction. It has a main harness port and two handlebar ports, with CAN shared in parallel and a fused power branch for each pod. I added current sensing using an INA293 and a 0.1-ohm shunt to help diagnose power and node problems.

[Original journal and screenshot](https://fallen.hackclub.com/projects/prj_vAVFYd#journal-jrn_wbHmP5)

# 2026-11-17: Shared schematic blocks

**Total time spent: 1h**

I copied the common STM32, crystal, CAN, SWD and regulator circuits from AL Pod into the other module schematics. AL Core also needs USB, so I changed its CAN pins to PB8 and PB9 to accommodate both interfaces. The next step is adding each board's specific circuitry and then working on the PCB layouts.

[Original journal and six schematic screenshots](https://fallen.hackclub.com/projects/prj_vAVFYd#journal-jrn_d4HxEG)

# 2026-11-17: AL Pod schematic update

**Total time spent: 0.3h**

I added an 8 MHz YXC X32258MOB4SI crystal with two 18 pF C0G capacitors as a starting point; startup still needs checking on the actual board. I drew six button inputs, each with a 10k pull-up, 1k series resistor and 100 nF capacitor, plus PESD5V0S1UL protection on the button wires and PESD2CANFD24V-TR protection on CAN. I added SWD pads. ERC reported zero errors and 119 warnings; the warnings and footprints still need review.

[Original journal and screenshots](https://fallen.hackclub.com/projects/prj_vAVFYd#journal-jrn_R0H5Z7)

# 2026-11-17: AL Pod first schematic

**Total time spent: 0.53h**

I started the schematic with an STM32G431, 12 V to 5 V and 3.3 V regulators, and a TJA1044GT CAN transceiver, connecting the blocks with net labels.

[Timelapse](https://lapse.hackclub.com/timelapse/UMh0OX2UOjxY) · [Original journal and screenshot](https://fallen.hackclub.com/projects/prj_vAVFYd#journal-jrn_5wHVO2)

# 2026-11-17: ArcLoom research and schematic planning

**Total time spent: 4h**

I split the motorcycle harness into separate CAN nodes on a shared bus. I changed the handlebar plan so a small inline AL Pod reads six buttons near each handlebar, then sends their state over CAN FD using a four-wire power, ground, CAN high and CAN low harness. I planned seven button-side pads and four harness-side pads, with cable strain relief.

I selected the STM32G431 for its CAN FD controller and the TJA1044GT/3Z for its CAN interface and 3.3 V logic. Each button input starts with a 10k pull-up, 1k series resistor and 100 nF capacitor. I planned AL Switch, Core, Power, Output, Accessory and Link around the shared circuit. AL Output uses BTS70082 high-side switches; AL Link combines an STM32, ESP32-S3 and USB connection. The exact power protection, load handling and USB power arrangements still needed checking.

I imported KiCad symbols, footprints and 3D models for the STM32G431CBT6, TJA1044GT/3Z, MP9486AGN-Z, TLV62568DBVR, BTS70082EPAXUMA1 and ESP32-S3-MINI-1-N8 into a shared library. I still needed to verify the imported footprints and pin types, local availability and CAN termination at the two physical ends of the bus.

[Original journal, detailed pinout and screenshots](https://fallen.hackclub.com/projects/prj_vAVFYd#journal-jrn_LxH2JV)

# 2026-11-13: Initial ArcLoom research

**Total time spent: 2h**

I planned a modular motorcycle electrical system with seven PCB designs: handlebar pods, AL Switch, AL Core, AL Power, AL Output, AL Accessory and AL Link. A bike would use nine boards because the handlebar pods and switches are duplicated left and right. The modules share CAN FD, while the Windows app would handle mapping and diagnostics. The controls should continue to work without the app or wireless link.

I researched the TJA1044GT CAN transceiver, BTS70082EPAXUMA1 protected high-side outputs, MP9486 5 V supply and TLV62568 3.3 V supply. Before choosing fuses and final protection, I still need to measure lamp startup current, test the horn and find a suitable battery protection part locally. This early plan sent button wires to AL Switch; I revised that architecture in the later research entry.

[Original journal and screenshots](https://fallen.hackclub.com/projects/prj_vAVFYd#journal-jrn_vxH74L)
