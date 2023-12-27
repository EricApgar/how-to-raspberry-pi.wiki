How to install a specific version of Python to the RPi.

Example: I have a project that needs Python 3.7.8 to run properly but the RPi only comes with Python 3.9.2 by default. How do I install and use Python 3.7.8?

# pyenv Method:
[Great intro to pyenv](https://realpython.com/intro-to-pyenv/).

https://github.com/pyenv/pyenv?tab=readme-ov-file#unixmacos  
https://www.samwestby.com/tutorials/rpi-pyenv  
https://realpython.com/intro-to-pyenv/  
https://ggkbase-help.berkeley.edu/how-to/install-pyenv/  
https://github.com/pyenv/pyenv?tab=readme-ov-file#unixmacos  


## Install dependencies:
These are the packages that you need to build python from source (which is what pyenv does).
```
sudo apt install -y make build-essential libssl-dev zlib1g-dev libbz2-dev libreadline-dev libsqlite3-dev wget curl llvm libncurses5-dev libncursesw5-dev xz-utils tk-dev libffi-dev liblzma-dev python-openssl
```

## Install pyenv:
```
curl https://pyenv.run | bash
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