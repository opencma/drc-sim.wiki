A 5GHz, 802.11n compatible wireless interface is required to run drc-sim.

# rt2800usb

Wireless interfaces with the rt2800usb chipset work well with drc-sim.

[List of rt2800 devices](https://wiki.debian.org/rt2800usb)

## firmware-ralink

You will need to have the non-free repo enabled.

Edit `/etc/apt/sources.list`and the non-free repo. In the example line below, change the URL to the mirror your other repos use and change `jessie` to the appropriate release.

`deb http://ftp.us.debian.org/debian/ jessie contrib non-free`

Then run:

`apt update && apt install firmware-ralink`