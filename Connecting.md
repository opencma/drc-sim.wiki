After [installing](Install) drc-sim, the process of connecting to the Wii U can begin.

This guide will make use of the helper script `drc-sim-helper.py`. To handle this manually, see justjake's drc-sim-keyboard [readme](https://github.com/justjake/drc-sim-keyboard/blob/master/README.md#connect-to-the-wii-u).

# Network Addresses

The Wii U <> gamepad wireless access point uses the gateway IP `192.168.1.1`, the gamepad (and drc-sim) use `192.168.1.11`, and the Wii U uses `192.168.1.10`. The easiest network configuration, with normal network traffic, would avoid the `192.168.1.x` gateway and DHCP/static IPs.

Setting the IP of a router to `192.168.2.1` avoids conflicts with the Wii U and any modems using `192.168.0.1`.

# Helper Script

The helper script can handle pairing (syncing) with the Wii U and starting `drc-sim-backend.py`.

Run it with (as root):

`drc-sim-helper.py`

This will display an interactive menu.

## Getting the Key

`get_key`

### Wireless Interface

System interfaces will be scanned and compatible wireless interfaces will be shown. If no interfaces are shown the system has no 5Ghz wireless interfaces available.

Enter the number that corresponds to the wireless card (preferably not the active interface) that will connect to the Wii U.

### Network Manager (optional)

If the system has network-manager, there will be a prompt to set the previously chosen interface to unmanaged. This prevents network-manager from using this interface, allowing the helper script to connect to the Wii U (wpa_supplicant_drc). Unfortunately, it also prevents network-manger from using the interface for normal wireless connections.

**Network connectivity will be lost if the interface chosen is the system's primary interface.**

Note: `/etc/NetworkManager/NetworkManager.conf` is modified with the interface's MAC address added as an unmanaged device.

### PIN

At this point, a prompt for the WII U's pairing PIN will be displayed.

Start gamepad sync mode on the Wii U.

The screen will show a spade/heart/diamond/clover in a certain order.

♠ (spade) = 0 ♥ (heart) = 1 ♦ (diamond) = 2 ♣ (clover) = 3

Example: ♣♠♥♦ (clover, spade, heart, diamond) would equal 3012

Enter the key as four numbers. [Need Help](http://jsfiddle.net/rolandoislas/175p276s/embedded/result/)

### Searching/Connecting

The helper script will now search for the Wii U network and if found will attempt to pair with the provided PIN.

If it is successful the authentication data will be saved to `~/.drc-sim/connect_to_wii_u.conf`.

## Running Server

`run_server`

### Wireless Interface and Network Manager

Follow the previous steps for selecting the interface and dealing with Network Manager.

### Normal Interface

A list of interfaces, not including the Wii U interface, that are available on the system will be shown. 

Select an interface here that will be used for normal network traffic.

### Status

The status of `wpa_supplicant` and `drc-sim-backend` will be shown. When starting it can take a while for a connection to the Wii U to be established.