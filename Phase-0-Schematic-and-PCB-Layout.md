# Phase 0 Schematic & Board Layout

**Table of Contents**
* [Background info](https://github.com/wrh2/sputnik/wiki/Phase-0-Schematic-and-PCB-Layout#background-info)
* [Images](https://github.com/wrh2/sputnik/wiki/Phase-0-Schematic-and-PCB-Layout#images)
* [EagleCAD Files](https://github.com/wrh2/sputnik/wiki/Phase-0-Schematic-and-PCB-Layout#EagleCAD-Files)
* [Issues](https://github.com/wrh2/sputnik/wiki/Phase-0-Schematic-and-PCB-Layout#issues)

### Background info

We use [EagleCAD](https://en.wikipedia.org/wiki/EAGLE_(program)) for schematic design and [PCB](https://en.wikipedia.org/wiki/Printed_circuit_board) layout, and [OSH Park](https://oshpark.com/) for actually printing the circuit boards.

This page contains images and information on the Phase 0 development of hardware.

### Images 
* **Schematic**
    - [Schematic of breakout board for C3 V1](https://github.com/wrh2/sputnik/blob/master/Phase0/eagle/psas_c3_sch.png?raw=true)
    - [Schematic of breakout board for C3 V2](https://github.com/wrh2/sputnik/blob/master/Phase0/eagle/psas_c3_sch_v2.png?raw=true)
* **Layout**
    - [Layout of C3 V1](https://lh6.googleusercontent.com/-GUi5CSe9oKE/VkPmzt_j4kI/AAAAAAAAArM/yIW5NOfzUGY/w512-h343-no/2015-11-11.png)
    - [Layout of C3 V2](http://i.imgur.com/gnHRuKK.png)
    - [OshPark PCB Preview](https://lh3.googleusercontent.com/-Rna-7XfiBtc/Vko9U9VvrBI/AAAAAAAAAsc/E8OhUnOTdfM/s500/2015-11-16.png)

### EagleCAD Files (RAW)
* [**Schematic**](https://raw.githubusercontent.com/wrh2/sputnik/master/Phase0/eagle/psas_c3_team05.sch)
* [**Board Layout**](https://raw.githubusercontent.com/wrh2/sputnik/master/Phase0/eagle/psas_c3_team05.brd)

### Issues
1. Footprint for crystal is wrong, needs to be for 32MHz
    - [More info](https://github.com/wrh2/sputnik/issues/3)
2. LED footprint needs to be changed to match LED that was actually used
    - [More info](https://github.com/wrh2/sputnik/issues/4)
3. The battery charger setup is completely wrong.
    - [More info](https://github.com/wrh2/sputnik/issues/2)
4. RF traces should probably be bigger
    - [More info](https://github.com/wrh2/sputnik/issues/5)
5. Standoff holes should be standard size
    - [More info](https://github.com/wrh2/sputnik/issues/6)
6. Misc
    - [Battery charger LED](https://github.com/wrh2/sputnik/issues/8)
    - [Separate clocks](https://github.com/wrh2/sputnik/issues/7)
