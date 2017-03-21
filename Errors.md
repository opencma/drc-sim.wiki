# Unknown Error When Getting a Key from A Wii U

This usually occurs if wpa_supplicant(_drc) fails to launch.

Check the logs at `~/.drc-sim/log`.

## nl80211: Could not set interface '<interface_name>' UP

If this is in the log attmept to bring the interface up with ifconfig.

`ifconfig <interface_name> up`

A response of _SIOCSIFFLAGS: Cannot allocate memory_ is generally a sign of missing drivers. See [[wireless interface]].