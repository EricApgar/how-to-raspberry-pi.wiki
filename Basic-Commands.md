# Basic Commands:

Here is a list of useful command line commands.

### Update the RPi OS:
```
pi@raspberrypi:~ $ sudo apt-get update
pi@raspberrypi:~ $ sudo apt-get upgrade
```

### Open System Configuration:
```
pi@raspberrypi:~ $ sudo raspi-config
```

### Get IP Address:
```
pi@raspberrypi:~ $ ifconfig
```
The "wlan0" section should list the IP address.

### Get Hardware Info:
```
pi@raspberrypi:~ $ cat /proc/cpuinfo
```
Which version of the RPi this is (i.e. RPi 4B, 2 GB), and other hardware info.

