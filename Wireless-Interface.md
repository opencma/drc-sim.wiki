A 5GHz, 802.11n compatible wireless interface is required to run drc-sim.

The system should have the propers drivers installed before attempting to [[run|connecting]] or [[install]] drc-sim.

# Determining Compatibility

To see the frequencies of all wireless devices run:

`iwlist frequency`

For 802.11 standards compatibility (e.g. a,b,g,n):

`ifconfig -a`

# rt2800usb

Wireless interfaces with the rt2800usb chipset work well with drc-sim.

[List of rt2800 devices](https://wiki.debian.org/rt2800usb)