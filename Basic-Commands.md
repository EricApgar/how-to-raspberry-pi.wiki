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
The "wlan0" section should list the IP address.
```
pi@raspberrypi:~ $ ifconfig
```

### Get Hardware Info:
Which version of the RPi this is (i.e. RPi 4B, 2 GB), and other hardware info.
```
pi@raspberrypi:~ $ cat /proc/cpuinfo
```

### Generate an SSH Key:
If for some reason ssh isn't installed (should be installed by default on Raspberry Pi OS) the install ssh:
```
sudo apt install ssh
```

Create an ssh key:
```
ssh-keygen -t rsa
```
It will likely prompt for a location to store the key and a password for the key. You can hit enter several times to keep the default file location (/home/pi/.ssh/) and have no password on the ssh key (recommended).

If you are trying to enable ssh cloning via GitHub, open up the created "id_rsa.pub" file and copy paste the generate key contents into a newly created ssh key on GitHub.

### Activate a python virtual environment:
```
source ./.venv/bin/activate
```

### Default Location of Python Installation:
```
/usr/bin/python3.X
```