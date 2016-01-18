[[Hardware]]
## Transformers
Unlike many commercial products this one measures voltages of all three phases. 
Normally it is not needed as voltages differ only slightly and are shifted exactly 120 deg. in phase.

### Current
I've bought a bucket of electronic junk on auction site ($5).
Electronic energy meters junk.
![](https://github.com/TSalwach/ICPA/blob/master/photo/bucket.jpg)

I literally cut off current transformers from this one:
![](https://github.com/TSalwach/ICPA/blob/master/photo/ct_cutoff.jpg)

But You can use any other. Read everything here [OpenEnergyMonitor building blocks](http://openenergymonitor.org/emon/buildingblocks)
Choosing one You should check documentation for maximum current it can handle, and current ratio. 
I don't have such data for mine, but after some experiments I've found correct value for burden resistors.
It is very simple with use of oscilloscope.

I was using DIY oscilloscope - made from $30 [ST evaluation kit](http://www.st.com/web/catalog/tools/FM116/SC959/SS1532/PF259090)

[STM32F429 DISCO Oscilloscope](http://mikrocontroller.bplaced.net/wordpress/?page_id=3290)

![](https://github.com/TSalwach/ICPA/blob/master/photo/2.jpg)

### Voltage
"Voltage" transformers were also from same bucket, but from three other meters. I've placed them in custom made box, and carefully connected mains voltage side. On secondary they have two windings each. I've connected to SELV one.
Unfortunately mine introduce some distortion and I need to change them to some better ones. 
[http://openenergymonitor.org/emon/buildingblocks/different-acac-power-adapters](http://openenergymonitor.org/emon/buildingblocks/different-acac-power-adapters)

![](https://github.com/TSalwach/ICPA/blob/master/photo/3.jpg)

### Connection to MCU
MCU has 3,3V supply and analog reference. All signals must be within this range. This is done using only burden resistors on current transformer (100 Ohm), and voltage divider on voltage transformers (220 Ohm, 2.2 kOhm).
DC offset circuit is made from two 10k resistors and a 100uF capacitor.

At transformers all white-color wires are "common", orange are phase 1, green phase 2 and blue phase 3
Be careful how You connect them to not mistake phases.

Simplest circuit possible...maybe to simple, but it's safe and works for me. 

For correct interfacing with MCU protection and etc. look at mentioned application note.

![](https://github.com/TSalwach/ICPA/blob/master/photo/4.jpg)

### Power supply
Unlike standard energy meters this isn't supplied from the grid.  
Use any 5V power supply to power up Raspberry Pi. 
Circuit is well isolated from mains voltage.