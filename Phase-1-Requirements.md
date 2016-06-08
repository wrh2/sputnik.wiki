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
        - Use parts rated in an Industrial Operating Temperature Range (−40°C to 80°C)
    - Communication block ("radio")
        - Operate in the 70 cm band (436 to 438 MHz)
            - Use IARU specified frequency for RF comms and make appropriate changes if necessary
        - Meet FCC Amateur Radio Licensing requirements (Title 47 CFR part 97)
        - Meet 10km link budget
        - Have bidirectional communication interface to Payload via UART
        - Local storage for communication in/out queues
    - Energy storage
        - Use an energy storage system to power the energy when not in sunlight
    - Energy Switching/Control
        - Be able to seamlessly switch energy sources to the load (System Controller)
    - System controller ("Controller")
        - Radiation tolerant analogue "system watchdog" controller  
        - Power switches to turn other blocks on and off  
        - Monitor energy storage and energy harvesting systems (no)  
        - Communication link with communication block (kind of)  
    - CubeSat requirements
        - Conforms to latest CubeSat specification where applicable  
        - Fits in 1/4 1U CubeSat  
        - Weighs less than 250 g  
* **Should**
    - In general
        - Use as many COTS (Commercial Off The Shelf) parts as possible
    - Energy Storage      
        - Monitor the state of charge of the battery
            - Voltage
            - Current
            - Charge (Coulombs)
    - Environment
        - Operate in the Automotive Operating Temperature Range (−40°C to 125°C)
        - Be able to operate in a near-perfect vacuum
        - Handle 15g in the "Z" axis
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
   - Low Gain Radio
      - Drivers
         - Radio (9.6 kbps bi-directional communication using GFSK)
         - SPI
         - UART
   - System Controller
      - Drivers
         - I2C
         - UART
      - Simple demonstration of monitoring of power system through I2C
      - Simple demonstration of watchdog system to turn on and off other system blocks (????)  
- **System Level**
   - Radio works: 9.6 kbps bi-directional communication, using GFSK demonstrated over 10 km 
   - System controller can turn other blocks on and off (maybe?)

### Documents
[Requirements Document (PDF format)](https://github.com/wrh2/sputnik/blob/master/Phase1/requirements/sputnik_product_development_specification.pdf)

[Requirements Document (LaTex Source)](https://github.com/wrh2/sputnik/blob/master/Phase1/requirements/sputnik_product_development_specification.tex)