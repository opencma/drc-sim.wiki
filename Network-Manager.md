DRC Sim Server prompts to set the active wireless device to unmanaged in Network Manager's configuration file.

This prompt will only occur of two conditions are met:
- The file `/etc/NetworkManager/NetworkManager.conf` exists.
- The device is not listed as an unmanaged device via mac address.

# Uninstall (Allowing Network Manager to Manage the Device)

Remove the line(s) that start with `unmanaged-devices=` from /etc/NetworkManager/NetworkManager.conf.