###Welcome to the ECE411 wiki for PSAS's CubeSAT communication board project!

<b>Team</b><br>
Our practicum team is comprised of the following five students:<br>

Will Harrington - Computer Engineering, Embedded Systems<br>
Saroj Bardewa - Computer Engineering, Embedded Systems<br>
Michael Mathis - Computer Engineering, Embedded Systems<br>
Jake Heath - Electrical Engineering, Electromagnetics<br>
Shan Quinney - Electrical Engineering, Analog/RF<br>

<b>Goal</b><br>
The goal of this project is to rapidly prototype a device for the Portland State Aerospace Society that can be used for communication between a CubeSat and a ground station. This board will aid in the development of their mission to launch a CubeSat into Lower Earth Orbit (LEO).

The Portland State Aerospace Society (PSAS) has recently established a plan for developing a rocket that is capable of reaching Low Earth Orbit (LEO) to deliver a CubeSat sized payload with the hope of also developing a CubeSat and the infrastructure for supporting it. A CubeSat is a miniature satellite that can be used for scientific research in space. It has a volume of one liter (10cm cube), and has a mass of no more than 1.33kg. A ground station is a radio station located on earth that is designed for communication with spacecraft. The communication will be done via RF signal in the 436.5MHz which is within the UHF amateur radio band range. This newborn mission for PSAS is going to require significant electronics development for the rocket, cubesat, and ground station. Our group wants to take a small part in this process by rapidly prototyping a device that can be used for command, control, communications between a CubeSat and a ground station. A device like this is referred to as C3, a military concept that is vaguely applicable to the purpose of this device.

The prototype device itself will contain a microcontroller with an integrated transceiver that will be responsible for communications and operating peripherals using standard protocols such as UART, I2C, SPI, etc. There will be an antenna to accommodate communications in the 436.5MHz range, LEDs that indicate states of operation for the device, and some buttons for powering it on/off. 