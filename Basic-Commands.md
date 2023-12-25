Here are some useful basic command line commands. Since the Raspberry Pi OS is linux based, all of these are also in effect linux based commands.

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

### Find Default Location of Python Installation:
This takes advantage of the fact that the system variable "python" should correspond to the default installed python version. If you mess with this variable (for instance to set "python" to a newer version of python than the installed version), this location could change.
```
which python
```