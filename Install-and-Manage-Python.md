# Introduction

The RPi by default will come with some version of Python, but if you're going to be doing any work at all in Python, it's highly recommended to use virtual environments and have some way to manage multiple Python versions. This section will address the following:

* How do I install a specific version of Python?
* How do I install and manage multiple different versions of Python?
* How should I use and manage virtual environments?

Example:  
I have a project that needs Python 3.7.8 to run properly but the RPi only comes with Python 3.9.2 by default. How do I install and use Python 3.7.8?

# uv
TODO: Point to notes on uv for Python management.

## EVERYTHING BELOW HERE ON PYENV IS OBSOLETE

# pyenv
On Linux, "pyenv" is the preferred method of installing Python. It provides several major functions in one package:
1. Installation and management of multiple python versions.
0. Creation and management of virtual environments.

[Here](https://realpython.com/intro-to-pyenv/) is a more in depth into to pyenv.

## Install Dependencies
The OS needs some additional packages to build pyenv from source.

This command list is from Sam Westby's [site](https://www.samwestby.com/tutorials/rpi-pyenv) with similar instructions.
```
sudo apt install -y make build-essential libssl-dev zlib1g-dev libbz2-dev libreadline-dev libsqlite3-dev wget curl llvm libncurses5-dev libncursesw5-dev xz-utils tk-dev libffi-dev liblzma-dev openssl libgdbm-dev lzma lzma-dev tcl-dev libxml2-dev libxmlsec1-dev
```

Note that the command list from the RealPython intro had some issues and tossed an error. I still haven't figure out why one works and the other didn't, so I recommend using the above command list and not the one pointed to in the otherwise excellent intro from RealPython.

## Install pyenv
```
curl https://pyenv.run | bash
```

## Setup bash terminals to handle pyenv
From the pyenv github:

"Stock Bash startup files vary widely between distributions in which of them source which, under what circumstances, in what order and what additional configuration they perform. As such, the most reliable way to get Pyenv in all environments is to append Pyenv configuration commands to both .bashrc (for interactive shells) and the profile file that Bash would use (for login shells)."

First, add the commands to ~/.bashrc by running the following in your terminal:
```
echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.bashrc
echo 'command -v pyenv >/dev/null || export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.bashrc
echo 'eval "$(pyenv init -)"' >> ~/.bashrc
echo 'eval "$(pyenv virtualenv-init -)"' >> ~/.bashrc
```

Then, if you have ~/.profile, ~/.bash_profile or ~/.bash_login, add the commands there as well.

To add to ~/.profile:
```
echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.profile
echo 'command -v pyenv >/dev/null || export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.profile
echo 'eval "$(pyenv init -)"' >> ~/.profile
echo 'eval "$(pyenv virtualenv-init -)"' >> ~/.profile
```

To add to ~/.bash_profile:
```
echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.bash_profile
echo ''[[ -d $PYENV_ROOT/bin ]] && export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.bash_profile
echo 'eval "$(pyenv init -)"' >> ~/.bash_profile
echo 'eval "$(pyenv virtualenv-init -)"' >> ~/.bash_profile
```

## Restart the shell
```
exec $SHELL
```

You are now ready to use pyenv.

# Using pyenv

## Command List
The basic commands for using pyenv are described below, but the complete list of commands is referenced in the pyenv repo [here](https://github.com/pyenv/pyenv/blob/master/COMMANDS.md).

### Update pyenv
```
pyenv update
```

### See available versions of Python
```
pyenv install --list
```

### Install specific version of Python
```
pyenv install <python-version>
```

Example:
```
pyenv install 3.10.13
```

---
## Python versions vs. RPi hardware
Depending on the RPi board and the Python version, there could be issues installing certain newer versions of Python, possibly due to the amount of memory required for installation. More recent versions can cause the system to lock up and require a hard restart. If the installation takes a long time (30+ min), or the green status light enters a constant on/off blinking state (~1 blink per second) the system is probably frozen and needs a reboot. 

It might be possible to create a "swap" file to handle the memory issues. Not all versions of python have been extensively tested for this compatibility issue, but here are some combinations I have tested:

| Model | Successfully Installed |
|-|-|
| Raspberry Pi Zero 2 W | <= Python 3.9.6 |
| Raspberry Pi 4B (1 GB) | <= Python 3.11.0 |
---

### See all installed versions of Python
```
pyenv versions
```

### Uninstall Python version
```
pyenv uninstall <python-version>
```

### Create Virtual Environment
```
pyenv virtualenv <python-version> <env-name>
```

Example:
```
pyenv virtualenv 3.10.13 myEnv
```

### Activate Virtual Environment
```
pyenv activate <env-name>
```

After activating, you should see the name of the environment appear in the shell next to the user identifier: 
```
(myEnv) pi@raspberrypi:~ $
```

### Deactivate Virtual Environment
```
pyenv deactivate
```
Sometimes the virtual environment identifier, ex: (myEnv), fails to disappear when the environment is deactivated. Restarting the shell (described above) should fix this problem.

### List all Virtual Environments
```
pyenv virtualenvs
```

### Delete Virtual Environment
```
pyenv virtualenv-delete <env-name>
```

# Notes

## numpy and libopenblas library
Depending on the RPi model, it may not come with the "libopenblas-dev" package installed. The python numpy package seems to have issues without this library (something about it natively expecting it to be there) and since numpy is used for almost every python tool you'll write, it's good practice to install the library.

If you're using python numpy and hit a weird error related to this, then just install "libopenblas" (```sudo apt install libopenblas-dev```).

I believe the RPi Zero 2 W is the only model that won't have this package by default.

## Python Virtual Environments

My traditional workflow is:
1. Create a repo in GitHub.
0. Clone the repo to where I want it.
0. Create a virtual environment inside the repo.
    * Using pyenv will take care of this step.
0. Update the "requirements.txt" as I install needed packages.

Create and Maintain "requirements.txt"
The requirements.txt tracks all the libraries that are currently active for the virtual environment. If someone else clones the repo, this allows them to create a virtual environment based on the requirements.txt file. Make sure it is up to date. Note that the python version is not tracked in requirements.txt because it's not installed via pip. I always make it explicitly clear in my repos in the installation section which version of python is required to use this project.

Add all libraries installed in the current activated virtual environment to a requirements.txt file.
```
$ pip freeze > requirements.txt
```

If you have just cloned a repo and need to create a virtual environment from an existing requirements.txt:
```
$ pip install -r requirements.txt
```

List all the current installed libraries:
```
$ pip list
```

# Links
https://github.com/pyenv/pyenv?tab=readme-ov-file#unixmacos  
https://www.samwestby.com/tutorials/rpi-pyenv  
https://realpython.com/intro-to-pyenv/  
https://ggkbase-help.berkeley.edu/how-to/install-pyenv/  
https://github.com/pyenv/pyenv?tab=readme-ov-file#unixmacos  