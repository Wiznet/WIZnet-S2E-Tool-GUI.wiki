----
**Troubleshooting Guide contents**
* [Common Cases](#common-cases)
  * [Devices is not searched](#devices-is-not-searched)
  * [Cannot excute configuration tool](#cannot-excute-configuration-tool)
  * [Cannot excute configuration tool: another way](#cannot-excute-configuration-tool-another-way)
  * [Firmware cannot be uploaded](#firmware-cannot-be-uploaded)

----

## Common Cases

### Devices is not searched

Comming soon.

----

### Cannot excute configuration tool

Due to blockages by antivirus programs or other environmental factors,
The configuration tool may not be able to run normally.

In this case, try to execute after turning off the virus protection software.

If the problem persists, try the following step.

  * [Setup using python](https://github.com/Wiznet/WIZnet-S2E-Tool-GUI/wiki/Getting-started-guide#using-python)

----

### Cannot excute configuration tool: Another way

**1) Search for Python package installation path**

Open the CMD, and write the below command for find path.

`> python -m site --user-site`

Result ex)

* C:\Users\name\AppData\Roaming\Python\Python36\site-packages
* C:\Python36\lib\site-packages

**2) Add path to system environment variables**

_python package path_\PyQt5\Qt\plugins\platforms

Ex) 

* C:\Users\username\AppData\Roaming\Python\Python36\site-packages\PyQt5\Qt\plugins\platforms
* C:\Python36\lib\site-packages\PyQt5\Qt\plugins\platforms


----

### Firmware cannot be uploaded
Check if the ping request from PC to module is successful.
(When using Windows)
1) Run > Enter 'cmd' (windows command line)

   ![Entering 'cmd' command on Windows Run](https://wizwiki.net/wiki/lib/exe/fetch.php?w=400&tok=0c5e2f&media=products:wiz750sr:troubleshooting:windows_cmd.png)


2) `ping 192.168.xxx.xxx` (enter the allocated IP address)
3) Check response

   ![Ping request / reply success](https://wizwiki.net/wiki/lib/exe/fetch.php?w=500&tok=b90a1d&media=products:wiz750sr:troubleshooting:ping_success_0.png)
   ![Ping request / reply failed](https://wizwiki.net/wiki/lib/exe/fetch.php?w=500&tok=45d057&media=products:wiz750sr:troubleshooting:ping_failed_0.png)

