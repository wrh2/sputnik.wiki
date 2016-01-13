##### The importance of SPI

The MKW01Z128 is the microcontroller that is currently being used for the C3/Sputnik module. One of the reasons that this chip was chosen is due to the fact that it has an 'integrated' transceiver. But what does integration really buy us? Below is a list of some of the benefits that this offers us:

* Only need 1 crystal
    - Saves power
    - Less hardware
* No need for an extra IC
    - Easier hardware development
        * It's all on one chip!
    - Easier firmware development
        * Only need to write firmware for the microcontroller!

One would assume that by integrated that the manufacturer meant that they have somehow incorporated the transceiver into the microcontroller architecture and that it would be a [memory-mapped](https://en.wikipedia.org/wiki/Memory-mapped_I/O) peripheral. In actuality, the transceiver is on its own separate piece of silicon and connected to the microcontroller internally via a SPI peripheral which means it is NOT on the memory-map. It is possible to [bit-bang](https://en.wikipedia.org/wiki/Bit_banging) the registers for the SPI0 peripheral on the MKW01Z128 in order to talk to the transceiver. We did this for one of the very first versions of firmware for our breakout board. However, we do not recommend this and urge users to make use of a SPI driver for the MKW01Z128 to facilitate communication with the transceiver.

We are currently developing one and it can be found [here](https://github.com/wrh2/sputnik/tree/master/tools/drivers).