There are plenty of information on this topic, but if You like taking shortcuts please read:

[Texas Instruments SLAA577G - Implementation of a Three-Phase Electronic Watt-Hour Meter](http://www.ti.com/lit/an/slaa577g/slaa577g.pdf)

and _4.2.1 Computation Formulas_ for better code understanding.

I'm using [CooCox CoIDE 1.7.7](http://www.coocox.org/software/coide.php) to compile MCU code.
Thanks to integrated code repository and libraries code has only 400 lines (main.c).

Code outputs measurements as a JSON object [(sample)](https://github.com/TSalwach/ICPA/blob/master/docs/json_sample.js) between two framing tags DATA_START and DATA_END. 

Line count between those tags is constant.

Data is send via USART2 at 1000000 (1Mbit) baudrate every 5 seconds.

Meter can be used without Raspberry Pi part. 
You can change baudrate in main.c to 115200 and debug it in Windows.

