
**Overview contents**
- [Environment](#environment)
  - [Windows](#windows)
  - [Linux](#linux)
- [Support Devices](#support-devices)
  - [1 Port Serial to Ethernet Module](#1-port-serial-to-ethernet-module)
  - [2 Port Serial to Ethernet Module](#2-port-serial-to-ethernet-module)
  - [Pre-programmed MCU](#pre-programmed-mcu)


**WIZnet-S2E-Tool-GUI** is configuration tool for WIZnet S2E devices. \
Python interpreter based and it is platform independent. It works on version 3.6 python.

<!-- ![](https://github.com/Wiznet/WIZnet-S2E-Tool-GUI/blob/master/doc/images/wizconfig_main.png?raw=true) -->

<img src="https://github.com/Wiznet/WIZnet-S2E-Tool-GUI/blob/master/doc/images/wizconfig_main.png" width="80%"></img>




## Environment

### Windows 
- Windows 7  
- Windows 10  
- Windows 11  

  Recommended to use tool at a resolution of **1440*900 or higher.** \
  We plan to update to support lower resolutions in future versions.

  You can download Windows excutable file from [release page.](https://github.com/Wiznet/WIZnet-S2E-Tool-GUI/releases)


### Linux
- Ubuntu 
  
WIZnet-S2E-Tool-GUI is worked on **python 3.x** version.

Check the python version with below command

```
$ python --version
```

Install:

```
$ git clone https://github.com/Wiznet/WIZnet-S2E-Tool-GUI
$ cd WIZnet-S2E-Tool-GUI
$ sudo pip install -r requirements.txt
```

Now, run the configuration tool.
```
$ python main_gui.py
```

You can use the [CLI configuration tool](https://github.com/Wiznet/WIZnet-S2E-Tool) also.

## Support Devices


The list of devices supported by WIZnet-S2E-Tool-GUI is as follows.


### 1 Port Serial to Ethernet Module

- [WIZ750SR](https://docs.wiznet.io/Product/S2E-Module/WIZ750SR)
  - [WIZ750SR Github repository](https://github.com/Wiznet/WIZ750SR)
- [WIZ750SR-100](https://docs.wiznet.io/Product/S2E-Module/WIZ750SR-1xx-Series/WIZ750SR-100)
- [WIZ750SR-105](https://docs.wiznet.io/Product/S2E-Module/WIZ750SR-1xx-Series/WIZ750SR-105)
- [WIZ750SR-110](https://docs.wiznet.io/Product/S2E-Module/WIZ750SR-1xx-Series/WIZ750SR-110)
- [WIZ107SR](https://docs.wiznet.io/Product/S2E-Module/WIZ107SR) & [WIZ108SR](https://docs.wiznet.io/Product/S2E-Module/WIZ108SR)
- WIZ1x0SR Series
  - WIZ100SR
  - WIZ105SR
  - WIZ110SR
  - WIZ1000
  > **Note:** These devices do not provide a model name, so they are all displayed as `WIZ1x0SR` in the search results.
- WIZ5xxSR-RP Series
  - [WIZ500SR-RP](https://docs.wiznet.io/Product/S2E-Module/WIZ5xxSR-RP-Series/WIZ500SR-RP/overview)
  - [WIZ505SR-RP](https://docs.wiznet.io/Product/S2E-Module/WIZ5xxSR-RP-Series/WIZ505SR-RP/overview)
  - [WIZ510SR-RP](https://docs.wiznet.io/Product/S2E-Module/WIZ5xxSR-RP-Series/WIZ510SR-RP/overview)
- W55RP20-S2E
- W55RP20-S2E-2CH
- W232N
- IP20


### 2 Port Serial to Ethernet Module

- [WIZ752SR-120](https://docs.wiznet.io/Product/S2E-Module/WIZ752SR-12x-Series/WIZ752SR-120)
- [WIZ752SR-125](https://docs.wiznet.io/Product/S2E-Module/WIZ752SR-12x-Series/WIZ752SR-125)

### Pre-programmed MCU
- [W7500(P)-S2E](https://docs.wiznet.io/Product/Pre-programmed-MCU/W7500P-S2E/w7500p-s2e-EN)

