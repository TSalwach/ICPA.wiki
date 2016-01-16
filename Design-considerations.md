First steps lead me to [OpenEnergyMonitor](http://openenergymonitor.org/emon/).
I looked into 
https://github.com/openenergymonitor/EmonLib/blob/master/EmonLib.cpp

and found that is not something that I'm looking for.

* it's one phase only (3 phase = 3 Arduinos ~ still cheap for AVR based one but not so cheap for 12-bit resolution ARM based one )
* Arduino's way of using ADC's is very slow - only about 50 I,V samples per mains cycle. They do some "weird" filtering to deal with that.

I wanted:
* to collect all 3 phases currents and voltages simultaneously 
* to make AC waveform graphs 
* 12-bit resolution
* accuracy...as I plan to use only one device on whole home and like to see 1W difference on meter capable measuring some kWatts
* reactive power with sign (indication of capacitive or inductive load)
* to have frequency measurement like on [MainsFrequency.com](http://www.mainsfrequency.com/) - read the story behind that
* to have whole system in my home network - without need of internet connection and cloud storage
* **I love everything open and I wanted this project to be replicable, customizable and very simple**

After some research starting at [AC power](https://en.wikipedia.org/wiki/AC_power) I've found excellent application note:
[Texas Instruments SLAA577G - Implementation of a Three-Phase Electronic Watt-Hour Meter](http://www.ti.com/lit/an/slaa577g/slaa577g.pdf)

So I've decided that measurements will be done in MCU and sent over serial to some Linux computer.

I choose readily worldwide available MCU board and Raspberry Pi as web server. 

I could choose some more capable MCU and integrate web server into one, but I don't made this project to make and sell hardware (cost per unit does not bother me at all). 
Use of Raspberry will simplify things a lot and it is well documented and supported platform.
Also that configuration made this project very portable / replicable. 

I'm a software developer with an experience in systems integration. Whole career I connect one thing to another, electronics is just my hobby. 
From experience I know some things are simple in some environments. That's why code of this project is divided into many blocks.

* 350 lines of C code for MCU (not counting ton of headers and libraries)
* 20 lines of Bash
* 6 lines of Sed
* 300 lines of PHP
* 500 lines of JavaScript of which 450 are from customized examples

[[Docs]]