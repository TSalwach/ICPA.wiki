I'm using [CooCox CoIDE 1.7.7](http://www.coocox.org/software/coide.php) to compile MCU code.
Thanks to integrated code repository and libraries code has only 400 lines (main.c).

It outputs measurements as a JSON object [(sample)](https://github.com/TSalwach/ICPA/blob/master/docs/json_sample.js) between two framing tags DATA_START and DATA_END. 

Line count between those tags is constant.

Data is send via USART2 at 1000000 (1Mbit) baudrate every 5 seconds.

So meter can be used without Raspberry Pi part. 