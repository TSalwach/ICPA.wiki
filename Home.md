## Why?
I wanted to have real time power measurement of my home in my smartphone.
I've got one some long time ago, it was counting time between pulses on energy meter. It was sufficient, but when I upgraded my home to three phase AC I thought it would be nice to have some new gadget, so I've built one.
![Current and Voltage plots](https://github.com/TSalwach/ICPA/blob/master/screenshot/4.png)

## What it does?
It collects realtime currents and voltages on 6 channels, then it analyzes it and sends to Raspberry Pi which acts as web server.
It measures voltages and currents, about 555 samples for each sine wave period on 6 channels. After measurements it computes derivatives like RMS currents, apparent power and even current grid frequency. 
![Current and Voltage plots](https://github.com/TSalwach/ICPA/blob/master/screenshot/1.png)

## Is it simple?
As simple as it can be...
I have some years of experience on systems integration. It's built with minimum code, but various tools. 
It can be interesting project for You as it show how to "connect things easily".

## Is it "complete and customizable system"?
No. It just solves "my problem".  

[[Documentation]]