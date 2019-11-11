# Code for the Raspberry Pi

Code to ensure that the RPi to logs the data from the SDS100 sensor:

**99-sensors.rules** : Required to ensure that Pi logged data regardless of the USB port the SDS100 is plugged into.

**aqmon** : Python code that takes data from the SDS100 every DATA_INTERVAL (here 20s) and writes to CSV file named AQ_host_name_fn_date.csv



## Also on the Pi, but not yet on github:

Dropbox uploader
Anything else?  

