
**Common Configuration contents**
- [Search](#search)
- [Setting](#setting)
- [Firmware Upload](#firmware-upload)
  - [FW from Git](#fw-from-git)
- [Reset](#reset)
- [Factory Reset](#factory-reset)
- [Device-specific Notes](#device-specific-notes)


## Search

Open the configuration tool and click the 'Search' button. 

If the board is turned on and connected to the same network, 
the MAC address and device name of the searched device can be checked from the configuration tool.

When you click on a device, each of information appears in the right pane.

<img src="https://raw.githubusercontent.com/Wiznet/WIZnet-S2E-Tool-GUI/master/doc/images/wizconfig_main_V1.0.0.png" width="100%"></img>

### Device Search

You can start a search from the toolbar `Device Search` button as before.
The same action is also available from `File > Device Search`, and the shortcut key is `F5`.

<img src="https://raw.githubusercontent.com/Wiznet/WIZnet-S2E-Tool-GUI/master/doc/images/file-menu-device-search.png" width="280"></img>

This is useful when you want to trigger a new search quickly without moving the cursor back to the toolbar.

### Search Method - WIZ1x0SR (UDP:1460)

`Search method` now includes the `WIZ1x0SR (UDP:1460)` option.

<img src="https://raw.githubusercontent.com/Wiznet/WIZnet-S2E-Tool-GUI/master/doc/images/search-method-wiz1x0sr.png" width="280"></img>

When this option is enabled, the tool also searches for WIZ1x0SR devices over UDP port 1460.
Because an additional search path is used, total search time can increase.

Enable this option first, then run `Device Search`.

### Searching WIZ1x0SR devices

After `WIZ1x0SR (UDP:1460)` is checked and `Device Search` is executed, the tool can find the following devices through the WIZ1x0SR search flow:

- WIZ100SR
- WIZ105SR
- WIZ110SR
- WIZ1000

All of these devices are displayed in the searched result list as `WIZ1x0SR`.

When one of these devices is selected, its settings appear in the right pane using the previous-style WIZ1x0SR configuration layout.

<img src="https://raw.githubusercontent.com/Wiznet/WIZnet-S2E-Tool-GUI/master/doc/images/wiz1x0sr-config-ui.png" width="100%"></img>

### Retry Search

The search automatically retries up to 3 times by default, accumulating results across rounds to reduce missed devices.
The search stops early once the expected device count is reached.

- Configure via: Search options > **Set search retry count**

### Advanced Search Options

Fine-tune search behavior via Search options > **Advanced Search Options**.

#### Search Options

| Setting | Default | Description |
|---------|---------|-------------|
| Expected Device Count | 0 | When set to `0`, search always runs the full retry cycle. When set to N, search stops early as soon as N or more devices have been found — useful when you know the exact device count on the network |
| Max Retry Count | 3 | Number of search rounds. Results from all rounds are merged cumulatively |

#### Broadcast Search Timing (Phase 1)

| Setting | Default | Description |
|---------|---------|-------------|
| Broadcast Timeout | 3.0 s | Maximum wait for UDP broadcast responses per round. If no device responds within this window, the round ends and the next retry begins (recommended: 3.0 s normal / 2.0 s fast network / 5.0 s slow network) |
| Loop Select Timeout | 0.5 s | Wait time after the most recent device response before declaring the round complete. If another response arrives within this window, the timer resets. Increase for legacy or slow-responding devices |
| Signal Stabilization Delay | 50 ms | PyQt signal queue stabilization wait before emitting the result (0–1000 ms) |
| Skip Signal Delay *(Experimental)* | Off | Skip stabilization delay — saves ~50 ms but may cause signal queue instability |

**Timing breakdown**

Phase 3 (device info query) runs **once after all retry rounds complete**, not per round.
There is a **100 ms inter-round delay** between consecutive retry rounds.

- **No device found** — each round waits the full `Broadcast Timeout`:
  ```
  Total ≈ Max Retry Count × Broadcast Timeout + (Max Retry Count − 1) × 100 ms inter-round delay
  ```
  *Example (3 retries, 3.0 s timeout): 3 × 3.0 + 2 × 0.1 = **9.2 s** (Phase 1 only, no Phase 3)*

- **Devices found** — each round ends shortly after the last response:
  ```
  Per round ≈ (time of last response in that round) + Loop Select Timeout
  Phase 1 total ≈ Σ(round durations) + (rounds − 1) × 100 ms inter-round delay
  Phase 3 ≈ slowest single device query RTT  (all devices queried in parallel)
  Total ≈ Phase 1 total + Phase 3
  ```
  *Example (3 rounds, last response at 0.8 s/round, Loop Select 0.5 s, 10 devices, slowest 1.0 s):*
  *Phase 1 = 3 × (0.8 + 0.5) + 2 × 0.1 = **4.1 s**, Phase 3 ≈ **1.0 s** → Total ≈ **5.1 s***

#### Device Query Timing (Phase 3)

| Setting | Default | Description |
|---------|---------|-------------|
| Device Query Timeout | 1.5 s | Per-device info query timeout. All found devices are queried **in parallel**, so total Phase 3 time ≈ the slowest single device RTT, not the sum. Increase for legacy or slow-responding devices (recommended: 1.5 s normal / 2.0 s slow / 1.0 s fast) |

> **On-demand Query** (Debug section): When enabled, Phase 3 is skipped entirely during search — no device query is sent until the user clicks on a device. See below.

#### UI Settings

| Setting | Default | Description |
|---------|---------|-------------|
| Progress Bar Update Step | 10 % | Progress bar refresh interval. Lower value = smoother animation but higher CPU usage |
| Progress Bar Auto-hide Delay | 1000 ms | How long the progress bar stays visible after search completes |

#### Debug / Experimental

| Setting | Default | Description |
|---------|---------|-------------|
| Show Elapsed Time | Off | Display total search duration in the status bar after search completes (debug use) |
| On-demand Query *(Experimental)* | Off | **Disabled (default)**: Phase 3 runs automatically — device details are ready immediately when you click. **Enabled**: Phase 3 is skipped at search time; first click on a device triggers a live query (~1–2 s delay). Trade-off: faster search completion vs. per-device first-click latency |

## Setting

'Setting' button is used to apply your configurations. \
After changing the setting, press the button to advance the configuration.

* configuration setting success

  If the setting is performed successfully, you can check the following message displayed.

  <img src="https://raw.githubusercontent.com/Wiznet/WIZnet-S2E-Tool-GUI/master/doc/images/config_setok.png" width="40%"></img>

* configuration setting warning

  The device is responding but the response is not normal.
  (Incorrect response or include error message)

  <img src="https://raw.githubusercontent.com/Wiznet/WIZnet-S2E-Tool-GUI/master/doc/images/config_set_warning.png" width="45%"></img>

  In this case, check the following.

  * Device's firmware version
    
    If the device's firmware is old version, there may be a compatibility problem. 
    Then please use the latest firmware version.

* configuration setting fail

  <img src="https://raw.githubusercontent.com/Wiznet/WIZnet-S2E-Tool-GUI/master/doc/images/config_set_failed.png" width="30%"></img>

  This occurs when no response from the device after setting.

  If you get the failure message, it may be due to the following causes.

* Invalid command

  This occurs when an out-of-range value or an invalid value is entered.

  You can check the parameter that caused the error from the pop-up.

  <img src="https://raw.githubusercontent.com/Wiznet/WIZnet-S2E-Tool-GUI/master/doc/images/config_invalid.png" width="30%"></img>


## Firmware Upload

You can upload the firmware binary file from 'Upload' button.

Binary files can be found in the [WIZnet github](https://github.com/Wiznet) product repository or [S2E Documnet page.](https://docs.wiznet.io/Product/S2E-Module/s2e_module)

About WIZ750SR, refer to below links.

  **Get WIZ750SR Firmware**

* [Official release version](https://github.com/Wiznet/WIZ750SR/releases)
* [Development version](https://github.com/Wiznet/WIZ750SR/tree/master/Projects/S2E_App/bin)


  The following pop-up will appear if the firmware upload is complete.

  <img src="https://raw.githubusercontent.com/Wiznet/WIZnet-S2E-Tool-GUI/master/doc/images/config_upload_ok.png" width="35%"></img>

  When do device's firmware upload, use TCP port 50002 to upload firmware to the device. \
  Firmware upload can be unsuccessful due to firewall or virus protection software.

  In this case, try to upload after turning off the firewall or virus protection software.

  Please refer to this guide if still unsuccessful.
  * [Troubleshooting Guide: Firmware cannot be uploaded](https://github.com/Wiznet/WIZnet-S2E-Tool-GUI/wiki/Troubleshooting-Guide#firmware-cannot-be-uploaded)

  The module will not work properly if the firmware is not correctly uploaded.

  | **WARNING: DO NOT TURN OFF POWER DURING FIRMWARE UPLOADING IT CAN CAUSE MALFUNCTIONING** |
  | ---------------------------------------------------------------------------------------- |

### FW from Git

The `Upload` toolbar button now includes a dropdown menu with two options:

- **FW from local PC** — opens a file selection dialog (original behavior)
- **FW from Git** — downloads firmware directly from the official WIZnet GitHub repository

<img src="https://raw.githubusercontent.com/Wiznet/WIZnet-S2E-Tool-GUI/master/doc/images/firmware_upload_dropdown.png" width="35%"></img>

**How to use:**

1. Select a device from the device list.
2. Click the small dropdown arrow on the `Upload` button and choose **FW from Git**.
3. The FW from Git dialog opens, listing available firmware releases for the selected device.

<img src="https://raw.githubusercontent.com/Wiznet/WIZnet-S2E-Tool-GUI/master/doc/images/firmware_upload_fw_from_git.png" width="35%"></img>

4. Select the desired firmware version and click **Download & Load**.
5. The firmware file is downloaded automatically and loaded into the upload field.
6. Proceed with the normal firmware upload.

> **Notes:**
> - An internet connection is required.
> - The firmware download path can be changed via `Options > FW 다운로드 경로...`
> - Only **App (application)** binary files are used for firmware upload. Boot firmware is not supported.

## Reset

Option for reboot the device.

If you press the 'Reset' button, the confirmation window will appear like below. 

<img src="https://raw.githubusercontent.com/Wiznet/WIZnet-S2E-Tool-GUI/master/doc/images/config_reset.png" width="35%"></img>

Press 'Yes' button to reboot.

## Factory Reset

This is for initializes the device to the factory default state.
**Factory reset will reset all settings.**

If you press the 'Factory' button, the confirmation window will appear like below. 

<img src="https://raw.githubusercontent.com/Wiznet/WIZnet-S2E-Tool-GUI/master/doc/images/config_factory.png" width="45%"></img>

Press 'Yes' button to proceed factory reset.

The device will automatically reboot after the factory reset.

## Device-specific Notes

### WIZ107SR / WIZ108SR

WIZ107SR and WIZ108SR have the following differences from other supported devices:

| Item | WIZ107SR / WIZ108SR | Other devices |
|------|---------------------|---------------|
| Max baud rate | 230400 bps | Up to 3 Mbps (device-dependent) |
| TCP retransmission timeout (TR) | Not supported — hidden in UI | Supported on most devices |
| 9-bit data bit | Not available | Supported on select devices |
| PPPoE | Supported | Device-dependent |
| DDNS | Supported | Device-dependent |
| Serial interface | RS232 / RS422 / RS485 | RS232 (most devices) |
