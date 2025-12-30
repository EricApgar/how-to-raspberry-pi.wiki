# Introduction
The first time that you connect to the RPi, there are some recommended setup steps that will help you use the RPi to its full potential. These steps are all optional but they're part of the procedure I personally run every time I get a new Pi.

## Update the System

Update the package list, and apply (upgrade) all the currently installed packages.
```
sudo apt update
sudo apt upgrade
```

## Install Python
The RPi should come with a version of Python installed by default, but it's likely you will need a different version or multiple other versions for your project.

Install pyenv to manage multiple versions of python [here](https://github.com/EricApgar/raspberry-pi-how-to/wiki/Install-and-Manage-Python).

## Set up SSH Key
If you plan to use GitHub for managing repositories, I recommend setting up an SSH key that can connect your RPi to your GitHub account.

If for some reason ssh isn't installed (should be installed by default on Raspberry Pi OS) then install ssh:
```
sudo apt install ssh
```

Create an ssh key:
```
ssh-keygen -t ed25519 -C "<Tag for key>"
```
It will likely prompt for a location to store the key and a password for the key. You can hit enter several times to keep the default file location (/home/pi/.ssh/) and have no password on the ssh key (recommended - passwords aren't really needed as long as you don't post your key somewhere public).

To add the key to GitHub, open up the created "id_rsa.pub" file and copy paste the generated key contents into a newly created ssh key on GitHub.
