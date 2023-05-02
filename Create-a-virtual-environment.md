Creating a virtual environment allows you to cleanly manage different python libraries for specific projects. Every project you make should have an associated virtual environment and a "requirements.txt" file with the list of libraries needed for the project.

Specify the python version you need, and where the virtual environment is going to be created.

My traditional workflow is:
1. Create a repo in GitHub.
0. Clone the repo to where I want it.
0. Create a virtual environment inside the repo.
0. Update the "requirements.txt" as I install needed packages.

```
$ <full path to python.exe> -m venv <full path to environment folder>
```

Example:  
This will make a folder with all the virtual environment files inside you current folder and call it ".venv" which is pretty standard practice.
```
$ python -m venv ./.venv
```



```
$ python -m venv <path to env folder>
```

It's good practice to call the created environment folder "env".

Example:
```
$ python -m venv "/home/pi/Desktop/MyCoolRepo/env"
```

## Activate the environment.
```
$ cd <folder right above the env folder>
```

Example:
```
$ cd "/home/pi/Desktop/MyCoolRepo"
```

Activate:
```
$ source env/bin/activate
```

Deactivate:
```
$ deactivate
```
