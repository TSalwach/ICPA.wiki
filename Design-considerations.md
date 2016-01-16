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
* ** I love everything open and I wanted this project to be replicable **
 