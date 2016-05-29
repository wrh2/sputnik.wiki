## MKW01Z128 Programming Toolchain

The programming toolchain refers to the set of resources needed for using a specific microcontroller so you can do things like program/debug it. This article tries to explain some of the more important details of the toolchain for the C3/sputnik project.

##### Dependencies

Dependencies are pieces of software you need to in order to utilize the scripts and programs in our toolchain.

Currently, we use the pre-built GNU toolchain maintained by ARM known as [GCC ARM Embedded](https://launchpad.net/gcc-arm-embedded) and [OpenOCD (Open source On-Chip Debugger)](http://openocd.org/). Both pieces of software are essential for programming and debugging the microcontroller.

GCC ARM Embedded contains a compiler called arm-none-eabi-gcc that interprets our C code to ARM assembly, and it also contains arm-none-eabi-gdb which is just gdb for ARM based processors. If you've coded before, you probably recognize gcc and gdb. These are just versions of the same thing but for ARM based processors. The use of these tools is scripted away in the makefile so that a simple 'make' takes care of calling the compiler for us.

OpenOCD is a program that provides debugging, in-system programming and boundary-scan testing for embedded target devices. This program starts up a GDB server that supports a variety of JTAG probes. This allows us to send commands directly to the microcontroller. For instance, you can start up OpenOCD then start a telnet session to localhost on port 4444 and then type reset halt. This command will cause the microcontroller to reset and then halt operation. OpenOCD is akin to tools like avrdude but far more advanced in terms of its debugging features and obviously for ARM based MCUs (microcontroller units). This program is non-trivial and we recommend looking at the documentation for this program [here](http://openocd.org/doc-release/pdf/openocd.pdf) if you intend to make use of our toolchain. 

##### Debug Interface

The breakout board for the C3/Sputnik module has a connector for a SWD (Serial Wire Debug) interface. More information on SWD can be found [here](https://en.wikipedia.org/wiki/Joint_Test_Action_Group#Serial_Wire_Debug). This is the only supported debug interface for the MKW01Z128.

##### Debug Adapter

In order to make use of the debug interface, you need a debug adapter. The debug adapter that our toolchain currently supports is the [Olimex ARM-JTAG-20-10 adapter](https://www.olimex.com/Products/ARM/JTAG/ARM-JTAG-20-10/) connected to a [Olimex ARM-JTAG-SWD](https://www.olimex.com/Products/ARM/JTAG/ARM-JTAG-SWD/) which is connected to a [Olimex ARM-USB-TINY-H](https://www.olimex.com/Products/ARM/JTAG/ARM-USB-TINY-H/) which is then connected conveniently to one of the USB ports on your computer.

##### Example Manual Debug Procedure

After doing a `make write`, to debug the code you just flashed onto the microcontroller using GDB, follow the steps below. You will want multiple terminals or a terminal multiplexer such as [tmux](https://tmux.github.io/) to do this.

* start up openOCD in a terminal as such

        > openocd -f olimex_swd_kinetis.cfg

You should see something like...

        ```
        Open On-Chip Debugger 0.9.0 (2015-05-28-12:05)
        Licensed under GNU GPL v2
        For bug reports, read
                http://openocd.org/doc/doxygen/bugs.html
        Info : FTDI SWD mode enabled
        Info : add flash_bank kinetis kw01.flash
        adapter speed: 1000 kHz
        none separate
        cortex_m reset_config sysresetreq
        Info : clock speed 1000 kHz
        Info : SWD IDCODE 0x0bc11477
        Info : kw01.cpu: hardware has 2 breakpoints, 2 watchpoints
        Info : MDM: Chip is unsecured. Continuing.
        ```

At which point you can proceed to step 2. Note: you need to be in whatever directory that has the olimex_swd_kinetis.cfg file in order to do this.

* telnet to the openOCD server in another terminal

        > telnet localhost 4444

You should see something like this:

        ```
        Trying 127.0.0.1...
        Connected to localhost.
        Escape character is '^]'.
        Open On-Chip Debugger
        > 
        ```

You will want to halt the chip to attach gdb. Do this by entering "reset halt". It should result in something like this...

        ```
        Trying 127.0.0.1...
        Connected to localhost.
        Escape character is '^]'.
        Open On-Chip Debugger
        > reset halt
        MDM: Chip is unsecured. Continuing.
        target state: halted
        target halted due to debug-request, current mode: Thread 
        xPSR: 0x01000000 pc: 0x000000c4 msp: 0x1ffff400
        > 
        ```

* Attach gdb using yet another terminal

You must be in the working directory of the code to do this. (e.g. if you are debugging c3.c go to the directory where that file is)

Once you are in the working directory of the code you can issue the following command:

        > arm-none-eabi-gdb c3

You will see something like this...

        ```
        GNU gdb (GNU Tools for ARM Embedded Processors) 7.8.0.20150604-cvs
        Copyright (C) 2014 Free Software Foundation, Inc.
        License GPLv3+: GNU GPL version 3 or later <http://gnu.org/licenses/gpl.html>
        This is free software: you are free to change and redistribute it.
        There is NO WARRANTY, to the extent permitted by law.  Type "show copying"
        and "show warranty" for details.
        This GDB was configured as "--host=x86_64-apple-darwin10 --target=arm-none-eabi".
        Type "show configuration" for configuration details.
        For bug reporting instructions, please see:
        <http://www.gnu.org/software/gdb/bugs/>.
        Find the GDB manual and other documentation resources online at:
        <http://www.gnu.org/software/gdb/documentation/>.
        For help, type "help".
        Type "apropos word" to search for commands related to "word"...
        c3: No such file or directory.
        (gdb) 
        ```

Now type target remote:3333 to attach gdb. You will want to set a breakpoint for main by typing b main. Then type c for continue and you will be within the main function of c3.c

##### Example Auto Debug Procedure

We recently updated our makefile to accommodate quick debug sessions.

For example, you can check to see that your code compiles then flash it to the KW0x and automatically start up arm-none-eabi-gdb.

Lets say you were working on lgr.c. You can compile to code as such:

        > make lgr

Then you can flash it to the KW0x and automatically start up arm-none-eabi-gdb as such:

        > make gdb_lgr