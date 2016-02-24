# Design a C3 module for the CubeSat PSAS/OreSat project

**Table of Contents**
* [Introduction](https://github.com/wrh2/sputnik/wiki/Phase-1-Project-Proposal#introduction)
    - [Definitions](https://github.com/wrh2/sputnik/wiki/Phase-1-Project-Proposal#definitions)
    - [Description](https://github.com/wrh2/sputnik/wiki/Phase-1-Project-Proposal#description)
* [Background](https://github.com/wrh2/sputnik/wiki/Phase-1-Project-Proposal#background)
* [Concept](https://github.com/wrh2/sputnik/wiki/Phase-1-Project-Proposal#concept)
* [Timeline](https://github.com/wrh2/sputnik/wiki/Phase-1-Project-Proposal#timeline)
* [Deliverables](https://github.com/wrh2/sputnik/wiki/Phase-1-Project-Proposal#deliverables)

### Introduction

#### Definitions

A **CubeSat** is a miniature ("nano") satellite standard that is popular for educational and low-cost research use. Each "unit" of CubeSat is a cube 10 x 10 x 10 cm, which has a volume of one liter, and may have a mass of no more than 1.33kg. Up to 6 of these unit "cubes" can be added together to make a satellite.  The latest specifications can be found [here](http://cubesat.org/images/developers/cds_rev13_final2.pdf)

A **ground station** is a radio station located on earth that is designed for communication with spacecraft.

**C3** stands for Command, Control, and Communications. They are defined as follows:
* **Command**
    - The exercise of authority based upon certain knowledge to attain an objective.
* **Control**
    - The process of verifying and correcting activity such that the objective or goal of command is accomplished.
* **Communications**
    - Ability to exercise the necessary liaison to exercise effective command between tactical or strategic units to command.


#### Description

The Portland State Aerospace Society (PSAS) needs a [command, control, and communications](https://en.wikipedia.org/wiki/Command_and_control#Derivative_terms) system for their [CubeSat project](http://oresat.org/). The focus of this project will be rapidly prototyping this module. The code name for the module is [**Sputnik**](https://en.wikipedia.org/wiki/Sputnik_1) because of it's requirements to be a simple, reliable space system.

**Sputnik will have the following responsibilities:**
* Long distance RF communications to and from a 400kmn Low Earth Orbit
* Controlling and communicating with a payload that is housed within the CubeSat

On top of fulfilling these duties, it will need to be able to deal with a temperature range of -40C to 50C and radiation events that could cause components to [latch up](https://en.wikipedia.org/wiki/Latch-up). It will have to have a way for dealing with these events such as rebooting the entire module and/or [fault-tolerance](https://en.wikipedia.org/wiki/Fault_tolerance).

Aspects of this project include
* Building a C3 system from scratch to meet
    - The harsh environment of space
    - Compliance with governmental regulations
* Programming the system to perform the aforementioned duties
* Testing and verifying the device
* Documentation
* Adhering to the PSAS [open-source](https://en.wikipedia.org/wiki/Open_source) standard

### Background

A breakout board for the core component of this module, a microcontroller with an integrated transceiver, was produced in December of 2015 by a group of [ECE students from Portland State University](http://www.pdx.edu/ece/). The microcontroller is the MKW01Z128 from Freescale/NXP. We refer to it as the KW0x  (colloquially: quakz). This chip was chosen by PSAS to be the heart of this module. It offers a wealth of features including, but not limited to, an integrated transceiver capable of sub-1GHz Radio-Frequency communication using [GFSK modulation](https://en.wikipedia.org/wiki/Frequency-shift_keying#Gaussian_frequency-shift_keying).

The breakout board (pictured below) that was designed for this microcontroller was optimized for accessibility. It is described by its creators as "arduino-like". Indeed, there are rows of pin headers with labels and support circuitry to accommodate hardware developers. Some of the accommodations include literally access to EVERY pin, a USB to UART IC direct USB connected serial port as human-readable [ASCII](https://en.wikipedia.org/wiki/ASCII) text, a 1 cell [LIPO](https://en.wikipedia.org/wiki/Lithium_polymer_battery) battery, a battery connector with battery charger chip, two tri-color LEDs with jumpers for access, a [SWD](https://en.wikipedia.org/wiki/Joint_Test_Action_Group#Serial_Wire_Debug) programming connector, and the obligatory buttons and switches (on/off, reset).

![The KW0x breakout board](https://pbs.twimg.com/media/CUsamoCUYAETojI.jpg)

Significant software tools and firmware were also setup for the microcontroller. This includes an [OpenOCD](http://openocd.org) config, [Makefile](https://en.wikipedia.org/wiki/Makefile), header file containing all the register addresses, some basic "blinky light" code, and a SPI driver.

The project should be scoped for no more than 16 weeks.

### Concept

![Phase 1 High Level Diagram](https://github.com/wrh2/sputnik/blob/master/images/phase1/phase1_HL.png)  

![Phase 1 Low Level Diagram](http://i.imgur.com/S2sVzCN.png)

At the heart of Sputnik is the **KW0x** and the **Radio Infrastructure**. This is the communications pipeline. The **KW0x** will need support circuitry similar to that in the breakout board. It is connected to the **System Controller** and **Payload** via [UART](https://en.wikipedia.org/wiki/Universal_asynchronous_receiver/transmitter).

The **Radio Infrastructure** will consist of a [bandpass filter](https://en.wikipedia.org/wiki/Band-pass_filter), AC blocking network, a [Low-Noise Amplifier](https://en.wikipedia.org/wiki/Low-noise_amplifier), and a [Power Amplifier](https://en.wikipedia.org/wiki/RF_power_amplifier). It will be expecting a 50ohm [impedance](https://en.wikipedia.org/wiki/Electrical_impedance) for its load (the antenna) which is not within the scope of this project. It will need to be capable of producing 1 Watt of power for long distance communication.

The **Payload** is its own separate module that is not within the scope of this project. What it contains is undetermined but it can be assumed that it will consist of other electronic modules capable of UART communication.

The **System Controller** is likely to be another microcontroller that is [rad-hard](https://en.wikipedia.org/wiki/Radiation_hardening). It is the lifeline of Sputnik. It will be responsible for detecting the first sign of trouble and rebooting the module. It is also connected to the **Power Management System** via [I2C](https://en.wikipedia.org/wiki/I%C2%B2C). Provisions will need to be made to ensure that the controller is given a little bit of charge during a reboot cycle so that it can maintain control.

The entire architecture will have to run off of a single cell Li-Po battery pack that is connected to the **Power Management System**. The **Power Management System** will take input power from 6 [photovoltaic cells](https://en.wikipedia.org/wiki/Solar_cell). It will use this input power to charge the battery and power the module when possible. When there is no input power, the module will run off the battery.

### Timeline

Below is a table of time estimates for each aspect of the project. Some of these aspects can be done concurrently such as Hardware development and Firmware development. The sum of each aspect comes out to 20 weeks which is the maximum time allowed for an PSU ECE Capstone project since they transpire over two academic terms. However, since some aspects can be done in parallel, 20 weeks would be a worst case scenario.

Title                     | Description                                   | Est. Time Needed | 
------------------------- | --------------------------------------------- | ---------------- |
Project Planning          | Research, Project proposal, requirements      | 4 weeks          |
Hardware development      | System level design, schematics, board layout | 8 weeks          |
Firmware development      | Radio driver, UART, SPI, system controller    | 5 weeks          |
Device assembly & testing | Assembly, Validation & verification           | 2 weeks          |
Completed Prototype       | Presentation, demo, and delivery              | 1 weeks          |

### Deliverables

This section outlines what needs to be delivered to PSAS upon project completion.

- **Hardware**
   - 2 fully working Sputnik boards in the CubeSat 0 form factor (determined by PSAS)
   - UART to Sputnik radio adapter for test/debug
- **Firmware**
   - Basic Sputnik functionality for KW0x microcontroller
   - Drivers
      - Timers and Interrupts
      - SPI
      - UART
      - Radio demonstrating 9600 bps bi-directional communication using GFSK
   - System Controller
      - Simple demonstration of monitoring of power system
      - Simple demonstration of watchdog system to turn on and off other system blocks
- **System Level**
   - Radio works: 9600 bps bi-directional communication demonstrated over 10 km
   - System controller can turn other blocks on and off
