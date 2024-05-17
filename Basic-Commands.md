Raspberry Pi OS is based on the Debian Linux Distribution. As a result, most commands that work for Debian Linux should work on the RPi (this is good to keep in mind when googling how to do something).

Here are some useful command line commands.

### Update the RPi OS:
```
pi@raspberrypi:~ $ sudo apt update
pi@raspberrypi:~ $ sudo apt upgrade
```

The "update" command updates the system's list of all the most current packages.
The "upgrade" command actually installs the most current packages based on the updated list.

### Get OS Version:
Display to the screen the OS information (i.e. "Linux 12/bookworm") and other OS related information.
```
pi@raspberrypi:~ $ cat /etc/os-release
```

### Get Hardware Info:
Which version of the RPi this is (i.e. RPi 4B, 2 GB), and other hardware info.
```
pi@raspberrypi:~ $ cat /proc/cpuinfo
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

### Generate an SSH Key:
If for some reason ssh isn't installed (should be installed by default on Raspberry Pi OS) the install ssh:
```
pi@raspberrypi:~ $ sudo apt install ssh
```

Create an ssh key:
```
pi@raspberrypi:~ $ ssh-keygen -t rsa
```
It will likely prompt for a location to store the key and a password for the key. You can hit enter several times to keep the default file location (/home/pi/.ssh/) and have no password on the ssh key (recommended).

If you are trying to enable ssh cloning via GitHub, open up the created "id_rsa.pub" file and copy paste the generated key contents into a newly created ssh key on GitHub.

### Create a python virtual environment:
#### NOTE: Virtual Environments should be managed using "pyenv" (because it's better than venv). See wiki section on this. TODO: Clean this section out.

The generic format for creating a new environment using "venv" (venv is an environment creator package included in the standard library).
```
pi@raspberrypi:~ $ <full path to python.exe> -m venv <full path to new virtual environment>
```

You can use the python system variable to specify the python version, or point to the executable for the specific python version (if you have multiple installed).
```
pi@raspberrypi:~ $ python -m venv ./.venv  # Creates a folder ".venv" at current location with all the virtual environment files.
pi@raspberrypi:~ $ /usr/bin/python -m venv ~/Documents/.python_env  # Creates a folder "python_env" at specified location with all the virtual environment files.
```

### Activate a python virtual environment:
This assumes that you have already made a virtual environment (as a folder called ".venv").
```
pi@raspberrypi:~ $ source ./.venv/bin/activate
```

Once activated, the name of the activated virtual environment should appear in front of the username label in the command line.
```
(.venv) pi@raspberrypi:~ $
```

### Deactivate a python virtual environment.
```
(.venv) pi@raspberrypi:~ $ deactivate
```

The command line label specifying the current activated environment should disappear.

### Find default location of python installation:
This takes advantage of the fact that the system variable "python" should correspond to the default installed python version. If you mess with this variable (for instance to set "python" to a newer version of python than the installed version), this location could change.
```
pi@raspberrypi:~ $ which python
```

### List all available audio recording devices:
```
pi@raspberrypi:~ $ arecord --list-devices
```

### List all available audio playback devices:
```
pi@raspberrypi:~ $ aplay --list-devices
```