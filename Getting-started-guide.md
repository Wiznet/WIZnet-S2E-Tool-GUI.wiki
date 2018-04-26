----

**Getting started guide contents**
* [Configuration tool setup](#configuration-tool-setup)
  * [Using excutable file (only windows)](#using-excutable-file-exe)
  * [Using Python (Windows)](#using-python-Windows)
  * [Using Python (Linux)](#using-python-Linux)

----

## Configuration tool setup 
### Using excutable file (.exe)

You can download Windows executable file from [release page.](https://github.com/Wiznet/WIZnet-S2E-Tool-GUI/releases)

When the download is complete, run the Configuration Tool. \
You can see the main screen as shown in the following figure.

<img src="https://github.com/Wiznet/WIZnet-S2E-Tool-GUI/blob/master/doc/images/wizconfig_main.png" width="85%"></img>


If not, please refer to the following.

  [Troubleshooting Guide: Configuration tool cannot be excute](https://github.com/Wiznet/WIZnet-S2E-Tool-GUI/wiki/Troubleshooting-Guide#cannot-excute-configuration-tool)

----
### Using Python (Windows)

If you are having trouble using an executable file or you are using a different OS such as Linux and MAC OS,
you can run the configuration tool directly using Python.

**Step 1. Install Python 3**

Configuration Tool works on python version 3.x.
If you don't have Python, refer to [Python download page.](https://www.python.org/downloads/)

When installing Python, be sure to **check 'Add Python 3.X to PATH'** on the first screen.

<img src="https://github.com/Wiznet/WIZnet-S2E-Tool-GUI/blob/master/doc/images/install_python.png" width="60%"></img>
<Python3 install on windows>


**Step 2. Install python package**

Next, install the required python packages.

  Run > Enter 'cmd' (windows command prompt)

  `pip install pyqt5`

or,

  `pip install -r requirements.txt`

  <img src="https://github.com/Wiznet/WIZnet-S2E-Tool-GUI/blob/master/doc/images/pyqt5_install_cmd.png" width="75%"></img>

**Step 3. Execute configuration tool**

Download entire source code from [WIZnet-S2E-Tool-GUI GitHub page.](https://github.com/Wiznet/WIZnet-S2E-Tool-GUI)

Uncompress the downloaded source and open the folder, **run 'cmd' in that path** using search pane in File Explorer.

<img src="https://github.com/Wiznet/WIZnet-S2E-Tool-GUI/blob/master/doc/images/open_cmd.png" width="75%"></img>

now, run the configuration tool with the following command.

`python main_gui.py`


The command prompt window is used for loading, and when loading is completed, the GUI configuration tool is executed.

<img src="https://github.com/Wiznet/WIZnet-S2E-Tool-GUI/blob/master/doc/images/python_excute_gui.png" width="75%"></img>

----
### Using Python (Linux)

#### Check the python version

The Configuration Tool works on python version 3.x.

If you use Ubuntu Desktop 14.04 or later, python3 is installed by default. \
However, the linked version can be python2. 

You can check the current version of python with the below command.

`$ python --version`

If your current version is python2, \
you can either **change the default version** or, just **use the 'python3' command** instead of 'python'.

`$ python3 --version`


#### Install the package

Install the required package for using Configuration Tool.

`pip install -r requirements.txt`

If current version is python2, use 'pip3'.

`pip3 install -r requirements.txt`

#### Run

Run the tool using python.

`python main_gui.py`

<img src="https://github.com/Wiznet/WIZnet-S2E-Tool-GUI/blob/master/doc/images/wizconfig_linux.png" width="70%"></img>
