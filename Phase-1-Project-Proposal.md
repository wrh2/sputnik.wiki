# Design a C3 module for the CubeSat PSAS/OreSat project

### Intro
The Portland State Aerospace Society (PSAS) needs a [command, control, and communications](https://en.wikipedia.org/wiki/Command_and_control#Derivative_terms) module for their [CubeSat project](http://oresat.org/). This module is an essential piece of the infrastructure needed for a CubeSat. Therefore, the focus of this project will be rapidly prototyping this module. The callsign for the module is [**Sputnik**](https://en.wikipedia.org/wiki/Sputnik_1).

**Sputnik will have the following responsibilities:**
* Long distance RF communications to and from Low Earth Orbit (~400km)
* Communicating with a payload that is housed within the CubeSat
* Issue commands to this payload in order to control the CubeSat

On top of fulfilling these duties, it will need to be able to deal with a temperature range of -25C to 40C and radiation events that could cause components to [latch up](https://en.wikipedia.org/wiki/Latch-up). It will have to have a way for dealing with these events such as rebooting the entire module and/or [fault-tolerance](https://en.wikipedia.org/wiki/Fault_tolerance).

Aspects of this project include
* Building an electronic device from scratch to meet
    - The harsh demands of space
    - And compliance with governmental regulations
* Programming that electronic device to perform the aforementioned duties
* Testing and verifying the device
* Documentation
* Adhering to the PSAS [open-source](https://en.wikipedia.org/wiki/Open_source) standard

### Background

A breakout board for the core component of this module, a microcontroller with an integrated transceiver, was produced in December of 2015 by a group of [ECE students from Portland State University](http://www.pdx.edu/ece/). The microcontroller is the MKW01Z128 from Freescale/NXP. We refer to it as the KW0x  (colloquially: quakz). This chip was chosen by PSAS to be the heart of this module. It offers a wealth of features including, but not limited to, an integrated transceiver capable of sub-1GHz Radio-Frequency communication and [GFSK](https://en.wikipedia.org/wiki/Frequency-shift_keying#Gaussian_frequency-shift_keying).

The breakout board (pictured below) that was designed for this microcontroller was optimized for accessibility. It is described by its creators as "arduino-like". Indeed, there are rows of pin headers with labels and support circuitry to accommodate hardware developers. Some of the accommodations include literally access to EVERY pin, a USB2UART module for printing data to a serial port as human-readable [ASCII](https://en.wikipedia.org/wiki/ASCII) text, a 1 cell [LIPO](https://en.wikipedia.org/wiki/Lithium_polymer_battery) battery, a battery connector with battery charger chip, two tri-color LEDs with jumpers for access, [SWD](https://en.wikipedia.org/wiki/Joint_Test_Action_Group#Serial_Wire_Debug) connector, and the obligatory buttons and switches (on/off, reset).

![The KW0x breakout board](https://pbs.twimg.com/media/CUsamoCUYAETojI.jpg)

Significant software tools and firmware were also setup for the microcontroller. This includes an openOCD config, [Makefile](https://en.wikipedia.org/wiki/Makefile), header file containing all the register addresses, some basic blink an LED caliber code, and a SPI driver.

Building on this foundation, a group of ECE students should be able to complete a Sputnik prototype that can be used for a balloon test by June 2016. The project should be scoped for no more than 16 weeks.

### Concept

#### Definitions

A **CubeSat** is a miniature satellite that can be used for scientific research in space. It has a volume of one liter (10cm cube), and has a mass of no more than 1.33kg. 

A **ground station** is a radio station located on earth that is designed for communication with spacecraft.

#### High Level Diagram

![Phase 1 High Level Diagram](https://github.com/wrh2/sputnik/blob/master/images/phase1/phase1_HL.png)