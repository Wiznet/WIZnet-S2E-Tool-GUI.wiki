----

**Common Configuration contents**
* [Search](#search)
* [Setting](#setting)
* [Firmware Upload](#firmware-upload)
* [Reset](#reset)
* [Factory Reset](#factory-reset)

----

## Search

Open the configuration tool and click the 'Search' button. 

If the board is turned on and connected to the same network, 
the MAC address and device name of the searched device can be checked from the configuration tool.

When you click on a device, each of information appears in the right pane.

<img src="https://github.com/Wiznet/WIZnet-S2E-Tool-GUI/blob/master/doc/images/wizconfig_main_V1.0.0.png" width="100%"></img>

----
## Setting

'Setting' button is used to apply your configurations. \
After changing the setting, press the button to advance the configuration.

* configuration setting success

  If the setting is performed successfully, you can check the following message displayed.

  <img src="https://github.com/Wiznet/WIZnet-S2E-Tool-GUI/blob/master/doc/images/config_setok.png" width="40%"></img>

* configuration setting warning

  The device is responding but the response is not normal.
  (Incorrect response or include error message)

  <img src="https://github.com/Wiznet/WIZnet-S2E-Tool-GUI/blob/master/doc/images/config_set_warning.png" width="45%"></img>

  In this case, check the following.

  * Device's firmware version
    
    If the device's firmware is old version, there may be a compatibility problem. 
    Then please use the latest firmware version.

* configuration setting fail

  <img src="https://github.com/Wiznet/WIZnet-S2E-Tool-GUI/blob/master/doc/images/config_set_failed.png" width="30%"></img>

  This occurs when no response from the device after setting.

  If you get the failure message, it may be due to the following causes.

  * Invalid command
  
    This occurs when an out-of-range value or an invalid value is entered. \
    You can check the parameter that caused the error from the pop-up.

    <img src="https://github.com/Wiznet/WIZnet-S2E-Tool-GUI/blob/master/doc/images/config_invalid.png" width="30%"></img>

----
## Firmware Upload

You can upload the firmware binary file from 'Upload' button.

Binary files can be found in the [WIZnet github](https://github.com/Wiznet) product repository or [Wizwiki page.](https://wizwiki.net/wiki/doku.php?id=start)

About WIZ750SR, refer to below links.

  **Get WIZ750SR Firmware**

* [Official release version](https://github.com/Wiznet/WIZ750SR/releases)
* [Development version](https://github.com/Wiznet/WIZ750SR/tree/master/Projects/S2E_App/bin)


  The following pop-up will appear if the firmware upload is complete.

  <img src="https://github.com/Wiznet/WIZnet-S2E-Tool-GUI/blob/master/doc/images/config_upload_ok.png" width="35%"></img>

  When do device's firmware upload, use TCP port 50002 to upload firmware to the device. \
  Firmware upload can be unsuccessful due to firewall or virus protection software.

  In this case, try to upload after turning off the firewall or virus protection software.

  Please refer to this guide if still unsuccessful.
  * [Troubleshooting Guide: Firmware cannot be uploaded](https://github.com/Wiznet/WIZnet-S2E-Tool-GUI/wiki/Troubleshooting-Guide#firmware-cannot-be-uploaded)

  The module will not work properly if the firmware is not correctly uploaded.

  | **WARNING: DO NOT TURN OFF POWER DURING FIRMWARE UPLOADING IT CAN CAUSE MALFUNCTIONING** |
  |------------------------------------------------------------------------------------------|

----
## Reset

Option for reboot the device.

If you press the 'Reset' button, the confirmation window will appear like below. 

<img src="https://github.com/Wiznet/WIZnet-S2E-Tool-GUI/blob/master/doc/images/config_reset.png" width="35%"></img>

Press 'Yes' button to reboot.

----
## Factory Reset

This is for initializes the device to the factory default state.
**Factory reset will reset all settings.**

If you press the 'Factory' button, the confirmation window will appear like below. 

<img src="https://github.com/Wiznet/WIZnet-S2E-Tool-GUI/blob/master/doc/images/config_factory.png" width="45%"></img>

Press 'Yes' button to proceed factory reset.

The device will automatically reboot after the factory reset.