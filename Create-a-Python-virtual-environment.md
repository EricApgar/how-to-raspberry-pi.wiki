Creating a virtual environment allows you to cleanly manage different python libraries for specific projects. Every project you make should have an associated virtual environment and a "requirements.txt" file with the list of libraries needed for the project.

Specify the python version you need, and where the virtual environment is going to be created.



```
$ <full path to python.exe> -m venv <full path to environment folder>
```

Example:  
This will make a folder with all the virtual environment files inside you current folder.
```
$ python -m venv ./.venv
```

Calling it ".venv" or "env" is pretty standard practice, but you can call it whatever.

```
$ python -m venv <path to env folder>  # Generic command.
$ python -m venv "/home/pi/Desktop/MyCoolRepo/env"  # Example 1.
$ "/home/pi/python/python.exe" -m venv "./.venv"  # Example 2.
```

## Activate the environment.
Once the environment is created, it needs to be activated. Activating is different in Windows and Linux.

Open a command prompt (or VS Code Terminal, or shell, etc.) in the directory with the virtual environment.
```
$ cd "/home/pi/Desktop/MyCoolRepo"
```
Activate the environment.

Windows:
```
C:\ <name of env folder>\Scripts\activate.bat
C:\ .\venv\Scripts\activate.bat
```
Linux:
```
$ source <name of env folder>/bin/activate
$ source env/bin/activate
$ source ./.venv/bin/activate
```

Once you have activated the environment, you should see your command terminal change to indicate that the environment is now active. There should be the name of your environment folder preceding any new commands in the terminal.
```
(.venv) $ <type new commands here>
```

Deactivate the environment to activate a different environment, or just deactivate it.
```
$ deactivate
```

My traditional workflow is:
1. Create a repo in GitHub.
0. Clone the repo to where I want it.
0. Create a virtual environment inside the repo.
0. Update the "requirements.txt" as I install needed packages.

## Create and Maintain "requirements.txt"
The requirements.txt tracks all the libraries that are currently active for the virtual environment. If someone else clones the repo, this allows them to create a virtual environment based on the requirements.txt file. Make sure it is up to date.

```
$ pip freeze > requirements.txt
```

If you have just cloned a repo and need to create a virtual environment from an existing requirements.txt:
```
$ pip install -r requirements.txt
```

Notes:  
List all the current installed libraries:
```
$ pip list
```