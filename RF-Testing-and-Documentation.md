<p align="center"><b>RF Filter Design Documentation</b></p>

<b>Table of Contents</b><br>
[Front End Filter Design](https://github.com/wrh2/sputnik/wiki/RF-Testing-and-Documentation#front-end-filter-design)<br>
[Power Amplifier](https://github.com/wrh2/sputnik/wiki/RF-Testing-and-Documentation#power-amplifier)
<br>
[Proto-Board Testing](https://github.com/wrh2/sputnik/wiki/RF-Testing-and-Documentation#proto-board-testing)<br>
[Documents](https://github.com/wrh2/sputnik/wiki/RF-Testing-and-Documentation#documents)<br>
[Simulations](https://github.com/wrh2/sputnik/wiki/RF-Testing-and-Documentation#simulations)<br><br>

#####Front End Filter Design
Part of our practicum project involves the front end design for the CubeSat transceiver. This includes the signal filter(s), external signal amplification, and system antenna.
Antenna and Filter(s)<br>

There are two possible modes of operation for the transciever:
1. Single bidirectional port
  1. This requires a single antenna, a single filter, and an optional power 	amplifier (to boost the signal).
	Note: The MKW01Z128 has a low power built in PA, but we may need to 	boost the amplification beyond this, especially for the Capstone version.
  2. The low pass filter provided in the documentation seems to work great as 	a bidirectional filter.		
2. Dual port
  1. Here, we will construct two separate RF paths to the antenna; one path 	will act as the TX and the other as the RX.
  2. An external switch is required to switch the antenna between the receiver 	and transmitter.
  3. An optional external power amplifier can be included to boost the signal.
LTSpice simluations Rev.1
Starting with the high pass filter that is included in the data sheet (KW01DHRM Rev 1/2014):
1. Modified the two inductor values from 12nH to 14nH.

<p align="center">
<img src="http://i.imgur.com/WRXsVev.png">	
</p>

The green plot shows the frequencies that are passed using the original inductance of 12nH and the blue plot shows the result of using 14nH.
2. As noted above, this filter works fine for the bidirectional design.
Note the input and output of the filter can be switched without much loss in gain. A 50 load is used since the system expects a 50 connection to the antenna.

<p align="center">
<img src="http://i.imgur.com/I9ZwwOE.png">
</p>
<p align="center">
<img src="http://i.imgur.com/fW6MDwG.png">
</p>
<p align="center">
<img src="http://i.imgur.com/XYqhsYf.png">
</p>
<p align="center">
<img src="http://i.imgur.com/f09qHWd.png">
</p>


3. To improve the filter, I decided to cascade an additional low pass filter to the filter shown above. This will help remove any potentially unwanted 	harmonics. Below is a simulation to demonstrate the higher frequency attenuation.

<p align="center">
<img src="http://i.imgur.com/f93DuP2.png">
</p>
<p align="center">
<img src="http://i.imgur.com/uPnj90t.png">
</p>

Here, the gain of the filter is virtually unaffected when used in the intended direction; however, as seen below, the filter does not behave well as a bidirectional filter.

<p align="center">
<img src="http://i.imgur.com/JCB58Me.png">
</p>

This filter would still be an improvement if we use the dual port design
4. To improve the attenuation of the lower frequencies, I included another 2nd order high pass filter. This filter is shown below.

<p align="center">
<img src="http://i.imgur.com/lseufvy.png">
</p>

And the results are shown below. 

<p align="center">
<img src="http://i.imgur.com/sO8mdHq.png">
</p>

As can be seen below, the filter is still doing a great job passing the 433MHz signal 

<p align="center">
<img src="http://i.imgur.com/8Z0BgX4.png">
</p>

Again, this filter is only going to function as a directional filter. So, should only be used if we decide on the dual port design.
Notes:
1. We still need to determine whether we want to use the single port or dual port design. I am fairly sure that Andrew requested the dual port design, but if we are going to half-duplex the system it may not be necessary.
2. For either design, a PA filter is most likely needed. There is an internal PA that can be programmed. This will need further documentation.
3. The antenna design still needs attention. We need to discuss and decide on a type of antenna. Also, I like the idea of making and testing several prototypes before getting too deep into any single design. We should look at what other CubeSat antenna designs are like.
4. The above filter design included an error that omitted the appropriate input impedance of the source. This fix is included in the rev. 2 design and will be documented below.


Rev. 1 Eagle schematic and board layout

<p align="center">
<img src="http://i.imgur.com/yBQHJ9X.png">
</p>
<p align="center">
<img src="http://i.imgur.com/f8a43bP.png">
</p>

Note: The SMA connector part footprint was custom designed, as it was not found in the included parts library. On the rev.2 version, the pads are made smaller and slightly closer together to fit the part better.


LTSpice simluations Rev.2

<p align="center">
<img src="http://i.imgur.com/mv5UCvp.png">
</p>

<p align="center">
<img src="http://i.imgur.com/gZf7DHD.png">
</p>


This filter design does not have the high gain in the pass band of the rev 1 design, but the high gain was due to improper impedance matching of the filter to the source. I believe this filter response is closer to what the designers of the dev board filter intended. It still has a good bidirectional response and is capable of attenuating the second harmonic of the input signal by greater than 40dB.

<p align="center>
<img src="http://i.imgur.com/gnjfsWQ.png">
</p>

Note: I have been playing around with some different filter topographies and I am finding a theme where the band pass frequencies are less than unity.  This is where the amplification stage is necessary for the design to work.


Rev. 2 Eagle schematic and board layout

<p align="center">
<img src="http://i.imgur.com/7CirIeI.png">
</p>

<p align="center">
<img src="http://i.imgur.com/WoYMQgB.png">
</p>

Here, I am using a much tighter construction with components laid out almost next to each other so that the transmission lines are as short as possible. We are still using transmission lines that are not ideal. The ideal lines require a width that is about twice as wide and therefore are harder to work with in Eagle. A future plan will be to figure out how to make the wider transmission lines work with the pad size for the 0603 component parts.


LTSpice simluations Cauer Filter Design
I have just started working on a new design using a Cauer (elliptic) filter. I am using Elsie filter design software for this filter and am impressed with its frequency response.  The schematic, below, shows the response of the design after changing component values to those that should be available in the IEEE store.

<p align="center">
<img src="http://i.imgur.com/fknH4ph.png">
</p>

This is a 4 stage LC filter, so it will require more parts than the rev 2 design shown earlier. The response is great at attenuating most of the unwanted frequencies around our 433 MHz pass frequency. The second order harmonic is about -80dB.

<p align="center">
<img src="http://i.imgur.com/SFJq6mZ.png">
</p>

For a closer look at the pass band…

<p align="center">
<img src="http://i.imgur.com/B2z42uw.png">
</p>

And, of course, this filter has a great bidirectional response…

<p align="center">
<img src="http://i.imgur.com/5WLnjEM.png">
</p>

However, we decided that such a small pass-band would be extremely difficult to pinpoint in our design with the tools at our disposal. With this in mind, we stuck with using the Rev. 2 design since it has a larger pass-band that would allow more leeway.

#####Power Amplifier
Notes on power amplifiers:<br>
I have been collecting some info on possible external amplifiers for the transceiver. So far, I have downloaded data sheets for four different amps. My favorite thus far is the PGA-102+. Below I list some reasons why:<br>
* 3.3V operation
* 50MHz to 6GHz operation
* About 30dBm output IP3 at 3.3V<br>

Note: We may want to consider making the amp switchable so that it only draws max power if the signal is week.

#####Proto-Board Testing

Below are a couple of images taken from the output of the VNA that demonstrate the frequency response of the 3rd generation filter that we are designing for practicum this fall. In the first image, the response of the filter is shown with the pass band indicated by markers 1 and 2. Marker 3 is the intended signal of the filter - 436.5 MHz. Here, the desired frequency is slightly outside of the pass band.
Image 1. 3rd Rev pass band response without modification

<p align="center">
<img src="http://i.imgur.com/MXrrEL0.png">
</p>

In the image below, marker 3 shows the intended location of the 2nd harmonic of our 436.5 MHz signal. Here, the measured frequency is 647.41 MHz, which is well below the desire frequency of 873 MHz. Idealy, the 2nd harmonic will fall into the “dip” seen in the image. This is an intended result of the elliptical filter.
Image 2. 3rd Rev 2nd harmonic response without modification

<p align="center">
<img src="http://i.imgur.com/MJOxBdu.png">
</p>

In the next several images I intend to demonstarate how making a few modifications to the filter board improves the response of the filter. These modifications were carried out in two steps and each step will be analyzed individualy. Of note, no actual components were changed during these modifications.
First, I added copper tape to both the top and bottom edges of the board. I also soldered the SMA connectors to the ground plane on the bottom of the board. This, in essence, connects the lower and upper ground planes. In the image below, we see that after the modification was performed, the center frequency in the “dip” of the filter has increased by about 50 MHz. Also, the attenuation has increased from -49dB to -57dB at this frequency.
Image 3. 3rd Rev 2nd harmonic response with first modification

<p align="center">
<img src="http://i.imgur.com/l8QifG9.png">
</p>

Below, the 2nd harmonic of our signal is only -37dB down (we desire -40dB or greater).
Image 4. 3rd Rev 2nd harmonic response with first modification

<p align="center">
<img src="http://i.imgur.com/H56YtG4.png">
</p>

The final modification to the filter included drilling vias through the board to connect the bottom and top ground planes at specific points on the board. Most of the vias were placed next to the grounded side of components. Wire was used through the vias to connect the top and bottom layers by soldering the wire to either side. 
The pass band of the fitler is shown below. Here our signal is inside the bass band, but it is still to the far right. 
Image 5. 3rd Rev pass band response with final modification

<p align="center">
<img src="http://i.imgur.com/G7Jysar.png">
</p>

A close-up image of the pass band of the filter is shown below.
Image 6. 3rd Rev pass band response (close-up) with final modification

<p align="center">
<img src="http://i.imgur.com/rUh1hKz.png">
</p>

The next image shows the attenuation of the 2nd harmonic of our 436.5 MHz signal. Here, we see that the 2nd harmonic isnow attenuated -48.8dB (it was -37dB before). Remember, we need at least -40dB attenuation of the second harmonic, so this will now meet specifictaion.
Image 7. 3rd Rev 2nd harmonic response (close-up) with final modification

<p align="center">
<img src="http://i.imgur.com/owQMh00.png">
</p>

For comarison, the LTSpice simulation of this filter is shown below. It is interesting that the overall response is very simular between both the simulated filter and the built filter. The main difference is where the pass band of the two fall. The built filter is shifted down by about 50 MHz. 
Image 8. LTSpice plot of filter

<p align="center">
<img src="http://i.imgur.com/53jgYSA.png">
</p>

Image 9. LTSpice schematic of filter with s11 and s21

<p align="center">
<img src="http://i.imgur.com/ofLPsjk.png">
</p>

Below is an image of the filter board after the vias were drilled. Note: for future designs, the vias will be incorporated into the design and fabricated by the router. Notice how most of the vias are plased next to grounded components. One via is foating in the ground plane. This process is loosly called “stapling”. I suggest using this technique to form a line of vias on the board where the copper tape is not feasable. In escence, we will create a box around the RF waveguides to connect the ground plane on the bottom layer to the ground plane on the top layer.
Image 10. 3rd Rev board with via drillings

<p align="center">
<img src="http://i.imgur.com/c0gJOdt.png">
</p>

The image below shows the final design of this (3rd Rev) filter. The copper tape can be seen on the top and bottom of the board. Also, the solder joints are obvious where the vias were made and completed using wire. 
Image 11. 3rd Rev board complete

<p align="center">
<img src="http://i.imgur.com/88ZdDC4.png">
</p>

For comparison, the 1st, 2nd, and 3rd versions of the filters are shown below. We were able to shrink the board down in size by moving components closer together in each version. Also, we added an AC blocking network to the final design so it actually has more components than the previous two.
Image 12. 1st, 2nd, and 3rd Revs of the filter layout

<p align="center">
<img src="http://i.imgur.com/JFtX3BL.png">
</p>

Notes:
This filter is far from perfect, but should be fine to use for practicum
s11 needs some work. Currently we are passing about 60% - 70% of the signal at 436.5 MHz
We need to determine the bandwidth of the signal that we are going to use for the CubeSat so that we can adjust the pass band of the filter accordingly.
We could consider using tuneable capacitors to dial in the response of the next generation of this filter. I think we can choose 2 or 3 caps that will be significant enough in the response to make them tuneable. We can either tune them and leave them on the board or carefully desolder them and determine their actual capacitance by testing them at the signal frequency.

######Rev4
Today I made a few modifications to the rev. 3 filter that was discussed in the last document and measured the response on the VNA in the LID lab. My intentions were to improve two areas of the filter based on previous measurements. First, I hoped to move our signal of interest to the center of the pass band. Second, I hoped to improve the s11 response of the filter, and hence, improve the impedance match.<br>
To improve the center frequency of the filter, I decided to increase the inductor, L1, in the elliptical section of the filter and measure the change in response. First, I tried increasing the inductor from 15nH to 16nH, which is a fairly modest increase. Here, little change was observed on the VNA. Of note, the inductors that we are using have a 5% tolerance, and therefore, the 1nH change was not significant enough to make a noticeable difference. I next tried an 18nH inductor. Here I could see some shift in frequency, but the second harmonic was no longer properly attenuated. I ended up replacing the 15nH inductor, as this exercise was looking unsatisfying.<br>
I next removed the 15pF capacitor located at the beginning of the elliptical filter. I had noticed in simulation that varying this resistor over a small range had absolutely no effect on the “dip” created by the elliptical filter that we are using to attenuate the 2nd harmonic. I decided to use this cap to tune the impedance of the filter. In simulation, 12pF seemed to work really well, so this is the value I choose. To my satisfaction, the change in capacitance not only improved the impedance of the filter, it also centered the 436.5 MHz signal more in the pass band.<br>
Below is an image of the response of the filter after this modification. The s11 parameter has improved to -22dB and the s21 parameter is less than a dB down. A quick, back-of-the-naplin calculation shows that the filter is passing about 90% of the signal.

Image 1. Response of rev. 4 filter after capacitor change

<p align="center">
<img src="http://i.imgur.com/NVcjOC5.png">
</p>

The following image shows the attenuation of the second harmonic. Here, we wish to attenuate -40dB down, and indeed, we are getting around -42 dB at the required frequency.
Image 2 . Response of rev. 4 filter after capacitor change showing pass band and 2nd harmonic

<p align="center">
<img src="http://i.imgur.com/MOX2uFV.png">
</p>

#####Documents
[Filter](https://github.com/wrh2/sputnik/blob/master/RF_Materials/Antenna_Filters/Filter_documentation.docx?raw=true)<br>
[Amplifier](https://github.com/wrh2/sputnik/blob/master/RF_Materials/Antenna_Filters/Amplifier_documentation.docx?raw=true)<br>
[Proto-Board Rev.1-3](https://github.com/wrh2/sputnik/blob/master/RF_Materials/Antenna_Filters/Rev_3_filter.docx?raw=true)<br>
[Proto-Board Rev.4](https://github.com/wrh2/sputnik/blob/master/RF_Materials/Antenna_Filters/Rev_4_filter.docx?raw=true)<br>
[LTSpice Filter Designs](https://github.com/wrh2/sputnik/tree/master/RF_Materials/Antenna_Filters/LTSpice_filter_designs)<br>
[Eagle Designs](https://github.com/wrh2/sputnik/tree/master/RF_Materials/Antenna_Filters/eagle_designs)<br>
[Amplifier Datasheets](https://github.com/wrh2/sputnik/tree/master/RF_Materials/Antenna_Filters/power_amplifiers)<br>
[Prototype Photos](https://github.com/wrh2/sputnik/tree/master/RF_Materials/Antenna_Filters/prototype_photos)<br><br>

#####Simulations
[Simulation](https://github.com/wrh2/sputnik/raw/master/RF_Materials/Simulations/project%20front%20end%20433.asc)
