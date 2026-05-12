
## Layout

<img src="https://github.com/Wiznet/WIZnet-S2E-Tool-GUI/blob/master/doc/images/gui_layout.png" width="100%"></img>

The configuration tool is composed of four sections. Details of each section are available below.

### ① Icon Menu
Device search, save settings, firmware upload, device reset and Etc.
### ② Network Interface configuration
If using multiple network adapters, select the band to use
### ③ Device List
Lists the information of searched devices on the network
### ④ Search method
* Device search method
* Default: UDP broadcast
* Search retries automatically (up to 3 times) to reduce missed devices
* Configure retry count and advanced timing options via Search options menu
### ⑤ Status bar
Configuration Tool's working status
### ⑥ General options
* Device's general options
* Basic settings, Options, User I/O tab (WIZ750SR)
### ⑦ Each channel options
Options for each channel. If the device has more than 1 channel, it will display a multi-channel tab.

### ⑧ Terminal Panel

A built-in terminal utility that replaces the need for external tools like Hercules. Opens as a panel attached to the right side of the main window.

- **Toggle:** toolbar `Terminal` button, `Options > Terminal` menu, or `Ctrl+T`
- **Tabs:** UDP / TCP Client / TCP Server / Serial
- The panel snaps to the right of the main window and follows as it moves.
- Drag to detach; click 📌 to re-snap at any time.

![Terminal Panel](https://github.com/Wiznet/WIZnet-S2E-Tool-GUI/blob/master/doc/images/terminal_panel_window.png?raw=true)
