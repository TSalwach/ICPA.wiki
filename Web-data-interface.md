Current data is stored in three files:
* /icpa/tmp/data - as received from MCU
* /icpa/tmp/data_live - parsed by PHP, added tariff data and kWh, removed waveforms
* /ipca/tmp/pwr-2015-xxx - [SQLite](https://www.sqlite.org/) database consisting table 'edata' in each row there is same data as in data_live + current time (epoch)

Data is polled by web application:

* POWER pane poll 
** in 5 seconds intervals from `/var/www/html/data/data.php' with parameter ?live=1
** at load from `/var/www/html/data/data_5min.php' to fill power chart with current data

*PLOTS pane poll from `/var/www/html/data/data.php'

