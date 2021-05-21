----
**Overview contents**
* [Environment](#environment)
* [Support Devices](#support-devices)
* [Layout](#layout)
----

**WIZnet-S2E-Tool-GUI** is configuration tool for WIZnet S2E devices. \
Python interpreter based and it is platform independent. It works on version 3.6 python.

![](https://github.com/Wiznet/WIZnet-S2E-Tool-GUI/blob/master/doc/images/wizconfig_main.png?raw=true)

----

## Environment

### Windows 
- Windows 7  
- Windows 10  

  Recommended to use tool at a resolution of **1440*900 or higher.** \
  We plan to update to support lower resolutions in future versions.

  You can download Windows excutable file from [release page.](https://github.com/Wiznet/WIZnet-S2E-Tool-GUI/releases)


### Linux
- Ubuntu \
  Not stable yet. This is will be updated soon.

  You can use [CLI configuration tool](https://github.com/Wiznet/WIZnet-S2E-Tool) before new update of GUI Tool.
  

----

## Support Devices

### 1 Port Serial to Ethernet Module
- [WIZ750SR](http://wizwiki.net/wiki/doku.php?id=products:wiz750sr:start)
  - [WIZ750SR Github page](https://github.com/Wiznet/WIZ750SR)
- [WIZ750SR-100](http://wizwiki.net/wiki/doku.php?id=products:wiz750sr-100:start)
- [WIZ750SR-105](http://wizwiki.net/wiki/doku.php?id=products:wiz750sr-105:start)
- [WIZ750SR-110](http://wizwiki.net/wiki/doku.php?id=products:wiz750sr-110:start)
- [WIZ107SR](http://www.wiznet.io/product-item/wiz107sr/) & [WIZ108SR](http://www.wiznet.io/product-item/wiz108sr/)

### 2 Port Serial to Ethernet Module
- [WIZ752SR-120](https://wizwiki.net/wiki/doku.php?id=products:s2e_module:wiz752sr-120:start)
- [WIZ752SR-125](https://wizwiki.net/wiki/doku.php?id=products:s2e_module:wiz752sr-125:start)

----

## Layout

<img src="https://github.com/Wiznet/WIZnet-S2E-Tool-GUI/blob/master/doc/images/gui_layout.png" width="100%"></img>

### ① Icon menu
Device configuration: search, setting, upload, reset, factory
Setup save/load: save config, load config
ETC: DevManager, Firewall, Exit

### ② Device list table
Lists of searched devices are displayed in the table from the network.

### ③ Search method
You can set the search method. The default setting is UDP broadcast.

### ④ Status bar
Shows the operating status of the device.

### ⑤ General options
Check and modify settings

### ⑥ Each channel options
Options for each channel.

----