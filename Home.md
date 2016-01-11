<p align="center"><b>Portland State Aerospace Society
C3/Sputnik Board</b></p>
<p align="center">
(Command, Control, Communications)</p>

<p align="center">
<img src = "http://www.nasa.gov/images/content/429961main_cubesat_1.jpg">
</p>  

<p align="center">
<b>Sputnik</b><br> 
ECE412, Winter 2016<br>    
</p>  

<p align="center"><b>
<u>Faculty advisor</u><br>
Dr. Christof Teuscher<br>
</p>

<p align="center"><b>
<u>Industry sponsor</u><br>
Andrew Greenberg<br>
</p>

<p align="center"><b>
<u>Team members</u><br>
Jake Heath<br>
Mike Mathis<br>
Shan Quinney<br>
William Harrington<br><br></b>
</p>


<p align="Left"><b>Welcome!</b></p>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Welcome to the wiki for the PSAS C3/Sputnik module project.

<p align="Left"><b>Objective</b></p>
&nbsp;&nbsp;&nbsp;&nbsp;The goal of this project is to rapidly prototype a device module for the Portland State Aerospace Society that can be used for command, control, and communications between a CubeSat and a ground station.

<p align="Left"><b>Background info</b></p>
The resources contained within this git repository are for that purpose. Development began in September 2015 and is ongoing. This project is sponsored by the Portland State Aerospace Society. As part of their open-source initiative, all the contents in this repository fall under the GNU GPL v2. See the [license](https://github.com/wrh2/sputnik/blob/master/LICENSE.md) for more details.

<p align="Left"><b>Some basics</b></p>
&nbsp;&nbsp;&nbsp;&nbsp;A CubeSat is a miniature satellite that can be used for scientific research in space. It has a volume of one liter (10cm cube), and has a mass of no more than 1.33kg. 

&nbsp;&nbsp;&nbsp;&nbsp;A ground station is a radio station located on earth that is designed for communication with spacecraft.

&nbsp;&nbsp;&nbsp;&nbsp;A device that can be used for command, control, communications is referred to as <b>C3</b>, [a military concept that is vaguely applicable to the purpose of this device](https://en.wikipedia.org/wiki/Command_and_control#Derivative_terms).

<p align="Left"><b>Phases of development</b></p>

&nbsp;&nbsp;&nbsp;&nbsp;For phase 0 of development, a breakout board containing a microcontroller with an integrated transceiver was developed. This module is responsible for communications and operating peripherals using standard bus protocols such as UART, I2C, SPI, etc. so easy access to these features on the microcontroller are done through a bunch of pin headers. There was an elementary antenna along with a matching network to accommodate communications in the 436 MHz - 438 MHz range. Also present are some LEDs that indicate states of operation for the device, and some buttons for powering it on/off/reset.

&nbsp;&nbsp;&nbsp;&nbsp;For phase 1 of development, our focus has now shifted to using the breakout board for further hardware development that entails a complete space-ready module.

<p align="Left"><b>Table of Contents</b></p>
* [Requirements](https://github.com/wrh2/sputnik/wiki/Requirements)
* [RF Testing and Documentation](https://github.com/wrh2/sputnik/wiki/RF-Testing-and-Documentation)
* [PCB Schematic and Board Layout](https://github.com/wrh2/sputnik/wiki/Schematic)
* [Phase 0 Bill of Materials](https://github.com/wrh2/sputnik/wiki/Bill-of-Materials-for-Phase-0)
* [Phase 0 Project Schedule](https://github.com/wrh2/sputnik/wiki/Phase-0-Project-Schedule)

 