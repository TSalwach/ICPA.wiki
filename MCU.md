[[Hardware]]
## MCU

At first I was looking at [EmonLib](https://github.com/openenergymonitor/EmonLib)
This library is not limited at Atmel AVR, but limited to Arduino environment and a way how it handles ADC data.
It handles it very slow.

Mine implementation uses MCU [DMA](https://en.wikipedia.org/wiki/DMA) feature to collect data from ADC.

I've chosen [STM32F072RB Nucleo board](http://www.st.com/web/catalog/tools/FM116/CL1620/SC959/SS1532/LN1847/PF260003) just because I had one on my desk and it cost me nothing :)
I've got one for free from polish STmicroelectronics representative.

It is low-end of ST MCUs but it's quite fast (48Mhz), have 12-bit ADC and just sufficient RAM - 16 Kb.
(1100 samples x 2 byte x 6 channels ~14 kB )

In fact You can use almost any ARM MCU supported by [CooCox CoIDE](http://www.coocox.org/software/coide.php).
You only need to find ADC DMA example and exchange those few lines of code. 

Nucleo boards are cheap and have also nice feature - build in ST Link programmer. Connected to Raspberry gives You ability to flash MCU from command line in a very simple way:

_mount /dev/sda /mnt_

_cp icpa.bin /mnt_

_umount /mnt_


ST Link has also capability to be usb serial converter, but implementation is somewhat broken. 
Works well with low baudrates on Windows, but under Linux it hangs often.
That's why Raspberry pi is connected by extra wire to it's hardware serial port.

Remember to update ST Link: [ST Link update](http://www.st.com/web/en/catalog/tools/PF260217)