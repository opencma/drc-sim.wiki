A 5GHz, 802.11n compatible wireless interface is required to run drc-sim.

The system should have the propers drivers installed before attempting to [[run|connecting]] or [[install]] drc-sim.

# Determining Compatibility

To see the frequencies of all wireless devices run:

`iwlist frequency`

# Compatible USB Devices

- [List of rt2800 devices](https://wiki.debian.org/rt2800usb) - These should just work.
- [Panda N600](http://a.co/6E1Gwa3) - [Confirmed Working](https://gbatemp.net/threads/guide-hacking-the-wii-u-without-a-gamepad.469275/)

# Incompatible Devices

- Any Realtek devices - See [this issue](https://github.com/rolandoislas/drc-hostap/issues/1).