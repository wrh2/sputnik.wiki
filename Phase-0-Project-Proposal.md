# Design a breakout board for a C3 module that will be a part of the CubeSat PSAS/OreSat project

**Table of Contents**
* [Introduction](https://github.com/wrh2/sputnik/wiki/Phase-0-Project-Proposal#introduction)
    - [Some basics](https://github.com/wrh2/sputnik/wiki/Phase-0-Project-Proposal#some-basics)
    - [Background](https://github.com/wrh2/sputnik/wiki/Phase-0-Project-Proposal#background)
* [Project description](https://github.com/wrh2/sputnik/wiki/Phase-0-Project-Proposal#project-description)

### Introduction

#### Some basics

A **CubeSat** is a miniature satellite that can be used for scientific research in space. It has a volume of one liter (10cm cube), and has a mass of no more than 1.33kg. 

A **ground station** is a radio station located on earth that is designed for communication with spacecraft.

#### Background

The Portland State Aerospace Society (PSAS) has recently established a plan for developing a rocket that is capable of reaching Low Earth Orbit (LEO) to deliver a CubeSat sized payload with the hope of also developing a CubeSat and the infrastructure for supporting it. An essential piece of the CubeSat is a module we refer to as C3, which stands for [Command, Control, and Communications](https://en.wikipedia.org/wiki/Command_and_control#Derivative_terms).

The C3 module will be responsible for some very important tasks such as facilitating communication between the ground station and CubeSat, and monitoring other electronics within the CubeSat payload. Developing such a module is not trivial and will require multiple phases of development.

#### Project description

This project proposal is for the first phase of the project, which we refer to as Phase 0. The goal of this phase is to rapidly prototype a a breakout board for the Portland State Aerospace Society that can be used for further development of the C3 module.

In the first phase, phase 0, a breakout board will be produced that contains a microcontroller with an integrated transceiver. The microcontroller is the MKW01Z128 from Freescale/NXP, and it will be responsible for communications and operating peripherals using standard protocols such as UART, I2C, SPI, etc. There will be a simple antenna and filter network to accommodate RF communications in the [70cm (420 MHz - 450 Mhz) band] (https://en.wikipedia.org/wiki/70-centimeter_band), LEDs for debugging/status indicators, and some buttons for powering it on/off. It may even be battery powered to enable mobile use. The main purpose of this breakout board will be de-risk the MKW01Z128 and to enable further hardware development. As such, the design should be aimed at maximizing accessibility to the features of the MKW01Z128 and the supporting hardware around it. Ease of use should also be considered