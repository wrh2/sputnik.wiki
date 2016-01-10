## Product Development Specification

###Customer Requirements
&nbsp;&nbsp;&nbsp;&nbsp;The <b>Portland State Aerospace Society (PSAS)</b> needs a device module that can be used for command, control, communications between a <b>CubeSAT</b> and a <b>ground station</b>. A <b>CubeSAT</b> is a miniature satellite that can be used for scientific research in space. It has a volume of one liter (10cm cube), and has a mass of no more than 1.33kg. A <b>ground station</b> is a radio station located on earth that is designed for communication with spacecraft. Development of such a device is not trivial as it will need to be "space ready" and will require multiple phases of development.<br>

## Phase 0
&nbsp;&nbsp;&nbsp;&nbsp;The first phase of development involved finding and de-risking a microcontroller that is capable of handling command, control, and communications by making a breakout board. The breakout board should be the springboard needed for hardware development. Ideally it should allow easy access to key features of the microcontroller like UART, I2C, SPI, GPIO, ADCs/DACs, etc. for further development. Access to these features will rely on miscellaneous connectors such as .1 inch pin headers, USB, 6-pin JTAG, etc. Lastly and most importantly, as a project that is sponsored by PSAS it should adhere to their open source standards, while obeying governmental regulations.

&nbsp;&nbsp;&nbsp;&nbsp;The first phase of development concluded in December 2015. Four breakout boards were produced that meet the requirements below.

###Requirements for Phase 0
**Must**
* Have a transceiver for RF communications
* Have an antenna capable of 435 - 438MHz frequency band transmission
* Have visible indication of communication (such as LEDs)
* Have a bidirectional amplifier for RF communication
* Be able to fit within the CubeSat form factor (no bigger than 10cm x 10cm x 10cm)
* Be a breakout board
* Have access to UART
* Have access to I2C
* Have access to SPI
* Have access to GPIO
* Have access to ADCs/DACs

**Should**
* Use USB for interfacing
* Be able to send/receive data packets via RF communication
* Be capable of RF communication at a distances greater than 6 feet
* Be battery powered (as opposed to using lab power supplies) 
* If battery powered, utilize USB for recharging
* Comply with European Telecommunications Standard Institute (ETSI) and Federal Communications Commission (FCC) regulatory requirements
* Use a GNU GPL v3 license for all design work and software


**May**
* Be capable of long distance communication (250m-500m for example)
* Be capable of sending/receiving data packets
* Be capable of operation in space temperature range (-30C to 60C )
* Comply with Federal Aviation Administration (FAA) regulatory requirements

#####Phase 0 Documents
[Requirements Document (PDF format)](https://github.com/wrh2/sputnik/tree/master/requirements/product_development_specification.pdf)

[Requirements Document (LaTex Source)](https://github.com/wrh2/sputnik/tree/master/requirements/product_development_specification.tex)

## Phase 1
&nbsp;&nbsp;&nbsp;&nbsp;The second phase of development involves further developing the hardware for the device module and making it space ready.

This phase of development is underway as of January 4, 2016. Below are the current requirements for the project which is now going by the callsign Sputnik. This name has been chosen based on conceptual simularity to the Russian [Sputnik-1](https://en.wikipedia.org/wiki/Sputnik_1).

###Requirements for Phase 1
**Must**
* Environment
    - Have a radiation tolerant watchdog system
    - Be able to operate in an Industrial Operating Temperature Range (−40°C to 80°C)
    - Acceleration: must handle 15g in the "Z" axis
    - Vibration TBD
* Radio System
    - Operate in the 70 cm band (436 to 438 MHz)
    - Use IARU specified frequency for RF comms and make appropriate changes if necessary
    - Meet FCC Amateur Radio Licensing requirements (Title 47 CFR part 97)
    - Meet 400km ISS orbit link budget by a margin of 6 dB
* Energy storage
    - Use an energy storage system to power the energy when not in sunlight
    - Monitor the state of charge of the battery
        * Voltage
        * Current
        * Charge (Coulombs)
    - Charge the energy storage from energy harvesting system
* Energy harvesting
    - Handle 6 photovoltaic panel inputs
* Energy Switching/Control
    - Be able to seamlessly switch energy sources to the load
* System controller
    - Have an interface to the CubeSat payload
        * One or more standard logic level UARTs for communicating with payload
        * Power switches to turn payload on and off
    - Monitor energy storage and energy harvesting systems
* CubeSat requirements
    - Meets latest CubeSat specification
    - Fits in 1/4 1U CubeSat
    - Weighs less than 250 g

**Should**
* Use as many COTS (Commercial Off The Shelf) parts as possible
* Use Automotive Operating Temperature Range (−40°C to 125°C) or even military (-55°C to 125°C)
* Use a frequency of 436.5 MHz for RF comms

**May**
* Currently, none

#####Phase 1 Documents
[Requirements Document (PDF format)](https://github.com/wrh2/sputnik/tree/master/requirements/sputnik_product_development_specification.pdf)

[Requirements Document (LaTex Source)](https://github.com/wrh2/sputnik/tree/master/requirements/sputnik_product_development_specification.tex)
