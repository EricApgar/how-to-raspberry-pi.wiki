Here are some useful basic command line commands. Since the Raspberry Pi OS is linux based, all of these are also in effect linux based commands.

### Update the RPi OS:
```
pi@raspberrypi:~ $ sudo apt update
pi@raspberrypi:~ $ sudo apt upgrade
```

The "update" command updates the system's list of all the most current packages.
The "upgrade" command actually installs the most current packages based on the updated list.

### Get the OS Version:
```
cat /etc/os-release
```

### Open System Configuration:
This is the menu where some core features are organized (i.e. ssh, enabling VNC, password settings, account settings, etc.).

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

### Create a python virtual environment:

The generic format for creating a new environment using "venv" (venv is an environment creator package included in the standard library).
```
<full path to python.exe> -m venv <full path to new virtual environment>
```

You can use the python system variable to specify the python version, or point to the executable for the specific python version (if you have multiple installed).
```
python -m venv ./.venv  # Creates a folder ".venv" with all the virtual environment files.
/usr/bin/python -m venv ./.python_env  # Creates a folder "python_env" with all the virtual environment files.
```

### Activate a python virtual environment:
This assumes that you have already made a virtual environment (as a folder called ".venv").
```
source ./.venv/bin/activate
```

### Deactivate a python virtual environment.
```
deactivate
```

### Find default location of python installation:
This takes advantage of the fact that the system variable "python" should correspond to the default installed python version. If you mess with this variable (for instance to set "python" to a newer version of python than the installed version), this location could change.
```
which python
```