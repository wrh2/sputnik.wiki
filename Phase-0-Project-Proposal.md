<h5>Design a breakout board for a C3 module that will be a part of the CubeSat PSAS/OreSat project</h5>
The Portland State Aerospace Society (PSAS) has recently established a plan for developing a rocket that is capable of reaching Low Earth Orbit (LEO) to deliver a CubeSat sized payload with the hope of also developing a CubeSat and the infrastructure for supporting it. The goal of this project is to rapidly prototype a device for the Portland State Aerospace Society that can be used for command, control, and communication (aka [C3](https://en.wikipedia.org/wiki/Command_and_control#Derivative_terms)) between a CubeSat and a ground station.

This project will require multiple phases of development. In the first phase, phase 0, a prototype device will be produced that will contain a microcontroller with an integrated transceiver that will be responsible for communications and operating peripherals using standard protocols such as UART, I2C, SPI, etc. There will be an antenna to accommodate communications in the 436.5MHz range, LEDs that indicate states of operation for the device, and some buttons for powering it on/off. The main purpose of this prototype will be to serve as a breakout board for further hardware development. As such, the aim will be to design something that maximizes accessibility to the features of the microcontroller and the supporting hardware around it.

<h5>Some basics about the mission</h5>
A <b>CubeSat</b> is a miniature satellite that can be used for scientific research in space. It has a volume of one liter (10cm cube), and has a mass of no more than 1.33kg. 

A <b>ground station</b> is a radio station located on earth that is designed for communication with spacecraft. 

The communications will be done via RF signal in the 436-438 MHz range which is within the [70 cm amateur radio band](https://en.wikipedia.org/wiki/70-centimeter_band).