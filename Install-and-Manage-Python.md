How to install a specific version of Python to the RPi and manage it accordingly.

Example: I have a project that needs Python 3.7.8 to run properly but the RPi only comes with Python 3.9.2 by default. How do I install and use Python 3.7.8?

# pyenv
On Linux, "pyenv" seems to be the preferred method of installing python. It provides several major functions in one package:
1. Installation and management of multiple python versions.
0. Creation of virtual environments.

[Great intro to pyenv](https://realpython.com/intro-to-pyenv/).

## Links
https://github.com/pyenv/pyenv?tab=readme-ov-file#unixmacos  
https://www.samwestby.com/tutorials/rpi-pyenv  
https://realpython.com/intro-to-pyenv/  
https://ggkbase-help.berkeley.edu/how-to/install-pyenv/  
https://github.com/pyenv/pyenv?tab=readme-ov-file#unixmacos  


## Install dependencies:
These are the packages that you need to build python from source (which are what pyenv will use).

Threw an error about something. This command is from the intro to pyenv from RealPython [here](https://realpython.com/intro-to-pyenv/).
```
sudo apt install -y make build-essential libssl-dev zlib1g-dev libbz2-dev libreadline-dev libsqlite3-dev wget curl llvm libncurses5-dev libncursesw5-dev xz-utils tk-dev libffi-dev liblzma-dev python-openssl
```

Worked. This command list is from Sam Westby's [site](https://www.samwestby.com/tutorials/rpi-pyenv) with similar instructions.
```
sudo apt install -y make build-essential libssl-dev zlib1g-dev libbz2-dev libreadline-dev libsqlite3-dev wget curl llvm libncurses5-dev libncursesw5-dev xz-utils tk-dev libffi-dev liblzma-dev openssl libgdbm-dev lzma lzma-dev tcl-dev libxml2-dev libxmlsec1-dev
```

I still haven't figure out why one works and the other tossed an error. They're pretty similar and share a lot of overlap from the two commands.

## Install pyenv:
```
curl https://pyenv.run | bash
```

## Setup bash terminals to handle pyenv.
From the pyenv github:

"Stock Bash startup files vary widely between distributions in which of them source which, under what circumstances, in what order and what additional configuration they perform. As such, the most reliable way to get Pyenv in all environments is to append Pyenv configuration commands to both .bashrc (for interactive shells) and the profile file that Bash would use (for login shells)."

First, add the commands to ~/.bashrc by running the following in your terminal:
```
echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.bashrc
echo 'command -v pyenv >/dev/null || export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.bashrc
echo 'eval "$(pyenv init -)"' >> ~/.bashrc
```

Then, if you have ~/.profile, ~/.bash_profile or ~/.bash_login, add the commands there as well.

To add to ~/.profile:
```
echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.profile
echo 'command -v pyenv >/dev/null || export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.profile
echo 'eval "$(pyenv init -)"' >> ~/.profile
```

To add to ~/.bash_profile:
```
echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.bash_profile
echo ''[[ -d $PYENV_ROOT/bin ]] && export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.bash_profile
echo 'eval "$(pyenv init -)"' >> ~/.bash_profile
```

## Restart the shell:
```
exec $SHELL
```

## Update pyenv:
```
pyenv update
```

## See available versions of Python:
```
pyenv install --list
```

## Install specific version of Python:
```
pyenv install <python-version>
```

Example:
```
pyenv install 3.10.13
```

### Note: RPi Zero 2 W vs. Python Version
The Raspberry Pi Zero 2 W has issues installing certain later versions of Python, possibly due to the amount of memory required for installation. The latest version I was able to install was 3.9.6 - more recent versions caused the system to lock up and required a hard restart. It might be possible to create a "swap" file to handle the memory issues. Not all versions of python have been extensively tested for this compatibility issue. It's also possible this is due to a bad memory card.

### Note: Numpy and libopenblas library
I recommend installing "libopenblas" (```sudo apt install libopenblas-dev```). The python numpy package seems to have issues without this library (something about it natively expecting it to be there) and since numpy is used for almost every python tool you'll write, it's good practice to install the library.

## See all installed versions of Python:
```
pyenv versions
```

## Create Virtual Environment:
```
pyenv virtualenv <python-version> <env-name>
```

Example:
```
pyenv virtualenv 3.10.13 myEnv
```

## Activate Virtual Environment:
```
pyenv activate <env-name>
```

After activating, you should see the name of the environment appear in the shell next to the user identifier: 
```
(myEnv) pi@raspberrypi:~ $
```

## Deactivate Virtual Environment:
```
pyenv deactivate
```
Sometimes the virtual environment identifier, ex: (myEnv), fails to disappear when the environment is deactivated. Restarting the shell (described above) should fix this problem.

## List all Virtual Environments:
```
pyenv virtualenvs
```

## Delete Virtual Environment:
```
pyenv virtualenv-delete <env-name>
```

## TODO:
On Windows, this is a trivial process. You go to the Python Foundation website, download and install the specific version of Python you need, and you're done. A folder with the python .exe for that version and all associated files is made at the same location all your other python packages are created. On Linux (RPi) I feel like it should be just as easy, but it just doesn't seem that way. 

New [link](https://cloudcone.com/docs/article/how-to-install-python-3-10-on-debian-11/) to try here.

I may have been over complicating it with this method below. I need to look into this further.

The method referenced [here](https://www.youtube.com/watch?v=QdlopCUuXxw) is the only one that seemed to work for me.

## Access the terminal
Open a terminal instance.

## Run the easy installer
```
$ curl https://pyenv.run | bash
```

## Add pyenv to .bashrc:
Edit the .bashrc file with the command prompt.
```
$ sudo nano ~/.bashrc
```

Add the following three lines to the botton of the .bashrc file:

```
export PATH="$HOME/.pyenv/bin:$PATH"
eval "$(pyenv init --path)"
eval "$(pyenv virtualenv-init -)"
```

## Restart the terminal
```
$ exec $SHELL
```

## Install system packages
``` 
$ sudo apt-get install --yes libssl-dev zlib1g-dev libbz2-dev libreadline-dev libsqlite3-dev llvm libncurses5-dev libncursesw5-dev xz-utils tk-dev libgdbm-dev lzma lzma-dev tcl-dev libxml2-dev libxmlsec1-dev libffi-dev liblzma-dev wget curl make build-essential openssl
```

## Update pyenv
```
$ pyenv update
```

## Install python versions
```
$ pyenv install --list
$ pyenv install <Your python version>
```

Example:
```
pyenv install 3.7.8
```

## Set python version
```
$ pyenv local 3.7.12
```
or
```
$ pyenv shell 3.7.12
```
or
```
$ pyenv global 3.7.12
```

## To uninstall (in case you followed along and changed your mind)
```
$ rm -fr ~/.pyenv
```

Remove lines from .bashrc (sudo nano ~/.bashrc) that were added previously.