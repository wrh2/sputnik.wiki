### Design a C3 module for the CubeSat PSAS/OreSat project
The Portland State Aerospace Society (PSAS) needs a command, control, and communications module for their CubeSat project. This module will be an essential piece of the infrastructure needed for a CubeSat. A breakout board for the core components of this module was produced in December of 2015. Continuing that design and creating an actual prototype C3 module is the focus of this project. The callsign for the module is [**Sputnik**](https://en.wikipedia.org/wiki/Sputnik_1).

**Sputnik will have the following responsibilities:**
* Long distance RF communications to and from Low Earth Orbit (~400km)
* Communicating with a payload that is housed within the CubeSat
* Issue commands to this payload in order to control the CubeSat

On top of fulfilling these duties, it will need to be able to deal with a temperature range of -25C to 40C and radiation events that could cause components to [latch up](https://en.wikipedia.org/wiki/Latch-up). It will have to have a way for dealing with these events such as rebooting the entire module and/or [fault-tolerance](https://en.wikipedia.org/wiki/Fault_tolerance).

Building on the foundation that was formed in Fall of 2015, a group of ECE students should be able to complete a prototype that can be used for a balloon test by June 2016. The project should be scoped for no more than 16 weeks.

Aspects of this project include
* Building an electronic device from scratch to meet
    - The harsh demands of space
    - And compliance with governmental regulations
* Programming that electronic device to perform the aforementioned duties
* Testing and verifying the device
* Documentation
* Adhering to the PSAS [open-source](https://en.wikipedia.org/wiki/Open_source) standard


### High Level Diagram
![Phase 1 High Level Diagram](https://github.com/wrh2/sputnik/blob/master/images/phase1/phase1_HL.png)