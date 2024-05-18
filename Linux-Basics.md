# Introduction
Raspberry Pi OS is based on the Debian Linux Distribution. As a result, most commands that work for Debian Linux should work on the RPi (this is good to keep in mind when googling how to do something).


# Commands

### Update the OS:
```
sudo apt update
sudo apt upgrade
```

The "update" command updates the system's list of all the most current packages. The "upgrade" command actually installs the most current packages based on the updated list.

### Get OS Version:
Display to the screen the OS information (i.e. "Linux 12/bookworm") and other OS related information.
```
cat /etc/os-release
```

### Get Hardware Info:
Which version of the RPi this is (i.e. RPi 4B, 2 GB), and other hardware info.
```
cat /proc/cpuinfo
```

### Open System Configuration:
This is the menu where some core features are organized (i.e. ssh, enabling VNC, password settings, account settings, etc.).
```
sudo raspi-config
```

### Get IP Address:
The "wlan0" section should list the IP address.
```
ifconfig
```

### See if specific package is installed:
```
apt list <name of package>
```