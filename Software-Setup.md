# Introduction
The first time that you connect to the RPi, there are some recommended setup steps that will help you use the RPi to its full potential.

# Update the System

Update the package list, and apply (upgrade) all the currently installed packages.
```
sudo apt update
sudo apt upgrade
```

## Set up SSH Key
If you plan to use GitHub for managing repositories, I recommend setting up an SSH key that can connect your RPi to your GitHub account.

If for some reason ssh isn't installed (should be installed by default on Raspberry Pi OS) then install ssh:
```
sudo apt install ssh
```

Create an ssh key:
```
ssh-keygen -t rsa
```
It will likely prompt for a location to store the key and a password for the key. You can hit enter several times to keep the default file location (/home/pi/.ssh/) and have no password on the ssh key (recommended - passwords aren't really needed as long as you don't post your key somewhere public).

To add the key to GitHub, open up the created "id_rsa.pub" file and copy paste the generated key contents into a newly created ssh key on GitHub.
