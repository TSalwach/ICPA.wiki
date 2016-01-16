Raspberry is fed with standard Raspbian distribution. 
You should start with configuring network as some packages must be installed.

### Install packages
`sudo apt-get update`

`sudo apt-get install apache2 -y`

`sudo apt-get install php5 libapache2-mod-php5 php5-sqlite -y`

### Disable console on serial port

`sudo systemctl disable serial-getty@ttyAMA0.service`

Change /boot/cmdline.txt:
Disable console - remove `console=ttyAMA0,115200 console=tty1`

before:

`dwc_otg.lpm_enable=0 console=ttyAMA0,115200 console=tty1 root=/dev/mmcblk0p2 rootfstype=ext4 elevator=deadline fsck.repair=yes rootwait`

after: 

`dwc_otg.lpm_enable=0 root=/dev/mmcblk0p2 rootfstype=ext4 elevator=deadline fsck.repair=yes rootwait`



### Enable fast UART 
Add those to /boot/config.txt:

`init_uart_clock=64000000`

`init_uart_baud=1000000`

### Reconfigure filesystem to avoid frequent writes 
Add those lines to /etc/fstab:

`tmpfs           /var/log/apache2   tmpfs   size=20M          0       0`

`tmpfs           /icpa/tmp            tmpfs   size=40M          0       0 `


### Copy files to /icpa

### Copy files to /var/www/html

### configure directory permissions

`chown .www-data /icpa/data/stats`

`chmod 775 /icpa/data/stats`

`chown .www-data /icpa/tmp`

`chmod 775 /icpa/data/tmp`


## Configure autorun after boot
Add this line to /etc/rc.local - just below comments:

`/icpa/bin/get_data`




 