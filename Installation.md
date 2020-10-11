# Installation guide

Firstly, you need to make sure your system has the **Python** programming language available. You can check whether you have it or not by entering the following commands or both.

`python --version` <br>
`python3 --version`

After that, you can either use a virtual environment or not. If you decide not to use a virtual environment, then skip to the part after it and ignore the `deactivate` command.

## Virtual environment
If your system has both python 2 and 3, then choose the version you want.

`virtualenv -p python* [Environment name]` <br>

Replace the * with the python version you'd like to use for the project.

`source [environment name]/bin/activate` <br>


## Installing the packages

Before installing the Python packages, an important step would be updating **_setuptools_**, which can be done as follows:

`pip install --upgrade setuptools`

After doing this, you should also install a system package called **_portaudio_** . For MacOS, this is the way to install it:

`brew update` <br>
`brew install portaudio` <br>
`brew link --overwrite portaudio` <br>

For other operating systems, you should try performing this with your own respective package managers, such as yum for Red Hat based Linux distributions, and apt for Debian based Linux distributions, etc. 

To install the python packages you need, type in the following commands in a terminal window

`pip install -r requirements.txt` <br>
`pip install --upgrade google-api-python-client` <br>

After being done with the installation (__and execution), to disable the virtual environment enter the following command in your terminal window.

`deactivate`