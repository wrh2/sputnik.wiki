# Product Development Specification for Phase 1

**Table of Contents**
* [Background](https://github.com/wrh2/sputnik/wiki/Phase-1-Requirements#background)
* [Requirements](https://github.com/wrh2/sputnik/wiki/Phase-1-Requirements#requirements)
* [Deliverables](https://github.com/wrh2/sputnik/wiki/Phase-1-Requirements#deliverables)
* [Documents](https://github.com/wrh2/sputnik/wiki/Phase-1-Requirements#documents)

### Background
The second phase of development involves further developing the hardware for the device module and making it space ready.

This phase of development is underway as of January 4, 2016. Below are the current requirements for the project which is now going by the code name "Sputnik". This name has been chosen based on the similarity to the Russian [Sputnik-1](https://en.wikipedia.org/wiki/Sputnik_1) to be a simple, reliable space system..

### Requirements
* **Must** 
    - Environment
        - Be able to operate in an Industrial Operating Temperature Range (−40°C to 80°C)
        - Be able to operate in a near-perfect vacuum
        - Handle 15g in the "Z" axis
    - Communication block ("radio")
        - Operate in the 70 cm band (436 to 438 MHz)
            - Use IARU specified frequency for RF comms and make appropriate changes if necessary
        - Meet FCC Amateur Radio Licensing requirements (Title 47 CFR part 97)
        - Meet 400km ISS orbit link budget by a margin of 6 dB
        - Have bidirectional communication interface to Payload and System Controller
        - Local storage for communication in/out queues
    - Energy storage
        - Use an energy storage system to power the energy when not in sunlight
        - Monitor the state of charge of the battery
            - Voltage
            - Current
            - Charge (Coulombs)
        - Charge the energy storage using input from energy harvesting system
    - Energy harvesting
        - Handle 6 photovoltaic panel inputs
    - Energy Switching/Control
        - Be able to seamlessly switch energy sources to the load
    - System controller ("Controller")
        - Radiation tolerant "system watchdog" controller
        - Power switches to turn other blocks on and off
        - Monitor energy storage and energy harvesting systems
        - Communication link with communication block
    - CubeSat requirements
        - Conforms to latest CubeSat specification where applicable
        - Fits in 1/4 1U CubeSat
        - Weighs less than 250 g
* **Should**
    - In general
        - Use as many COTS (Commercial Off The Shelf) parts as possible
    - Environment
        - Operate in the Automotive Operating Temperature Range (−40°C to 125°C)
    - Communication block (“radio”)
        - Use a frequency of 436.5 MHz for RF communication
* **May** 	
    - Environment
        - Operate in Military Operating Temperature Range (-55°C to 125°C)


### Deliverables
- **Hardware**
   - 2 fully working Sputnik boards in the CubeSat 0 form factor (determined by PSAS)
   - UART to Sputnik radio adapter for test/debug
- **Firmware**
   - Basic Sputnik functionality for KW0x microcontroller
   - Drivers
      - Timers and Interrupts
      - SPI
      - UART
      - Radio demonstrating 600 kbps bi-directional communication using GFSK
   - System Controller
      - Simple demonstration of monitoring of power system
      - Simple demonstration of watchdog system to turn on and off other system blocks
- **System Level**
   - Radio works: 600 kbps bi-directional communication demonstrated over 10 km
   - System controller can turn other blocks on and off

### Documents
[Requirements Document (PDF format)](https://github.com/wrh2/sputnik/blob/master/Phase1/requirements/sputnik_product_development_specification.pdf)

[Requirements Document (LaTex Source)](https://github.com/wrh2/sputnik/blob/master/Phase1/requirements/sputnik_product_development_specification.tex)