A 5GHz, 802.11n compatible wireless interface that can enter AP mode is required to run drc-sim.

The system should have the proper drivers installed before attempting to [[run|connecting]] or [[install]] drc-sim.

# Compatible USB Devices

- [Panda N600](https://smile.amazon.com/dp/B00U2SIS0O) - [Confirmed Working](https://gbatemp.net/threads/guide-hacking-the-wii-u-without-a-gamepad.469275/)
- Linksys AE1000 - Confirmed Working

# Compatible Wifi Chips

- Broadcom BCM 4321 - [Confirmed Working](https://www.youtube.com/watch?v=Gwt3CbbNloc)

## Untested

- [List of rt2800 devices](https://wiki.debian.org/rt2800usb) - These might work.

# Incompatible Devices

- Any Realtek (drivers) devices - See [this issue](https://github.com/rolandoislas/drc-hostap/issues/1).
- TP-Link TL-WDN3200 - [Previously Working](https://rememberdontsearch.wordpress.com/2014/01/05/libdrc-wiiu-linux-setup-with-rt2800usb/) See issue [#21](https://github.com/rolandoislas/drc-sim-client/issues/21)

# Determining Compatibility

`iw list`

The command above should list information about all connected wireless devices. Compatible devices will need to support 5.x GHz (5xxx MHz) and have **AP** listed as a supported interface mode.

Example output:
```
#iw list
Wiphy phy2
	...
	Supported interface modes:
		 * IBSS
		 * managed
		 * AP
		 * monitor
		 * P2P-client
		 * P2P-GO
	...
		Frequencies:
			* 5170 MHz [34] (disabled)
			* 5180 MHz [36] (20.0 dBm) (no IR)
			* 5190 MHz [38] (20.0 dBm) (no IR)
			* 5200 MHz [40] (20.0 dBm) (no IR)
			* 5210 MHz [42] (20.0 dBm) (no IR)
			* 5220 MHz [44] (20.0 dBm) (no IR)
			* 5230 MHz [46] (20.0 dBm) (no IR)
			* 5240 MHz [48] (20.0 dBm) (no IR)
			* 5260 MHz [52] (20.0 dBm) (no IR, radar detection)
			* 5280 MHz [56] (20.0 dBm) (no IR, radar detection)
			* 5300 MHz [60] (20.0 dBm) (no IR, radar detection)
			* 5320 MHz [64] (20.0 dBm) (no IR, radar detection)
			* 5500 MHz [100] (20.0 dBm) (no IR, radar detection)
			* 5520 MHz [104] (20.0 dBm) (no IR, radar detection)
			* 5540 MHz [108] (20.0 dBm) (no IR, radar detection)
			* 5560 MHz [112] (20.0 dBm) (no IR, radar detection)
			* 5580 MHz [116] (20.0 dBm) (no IR, radar detection)
			* 5600 MHz [120] (20.0 dBm) (no IR, radar detection)
			* 5620 MHz [124] (20.0 dBm) (no IR, radar detection)
			* 5640 MHz [128] (20.0 dBm) (no IR, radar detection)
			* 5660 MHz [132] (20.0 dBm) (no IR, radar detection)
			* 5680 MHz [136] (20.0 dBm) (no IR, radar detection)
			* 5700 MHz [140] (20.0 dBm) (no IR, radar detection)
			* 5745 MHz [149] (20.0 dBm) (no IR)
			* 5765 MHz [153] (20.0 dBm) (no IR)
			* 5785 MHz [157] (20.0 dBm) (no IR)
			* 5805 MHz [161] (20.0 dBm) (no IR)
			* 5825 MHz [165] (20.0 dBm) (no IR)
			* 5920 MHz [184] (disabled)
			* 5940 MHz [188] (disabled)
			* 5960 MHz [192] (disabled)
			* 5980 MHz [196] (disabled)
			* 6000 MHz [200] (disabled)
			* 6020 MHz [204] (disabled)
			* 6040 MHz [208] (disabled)
			* 6060 MHz [212] (disabled)
			* 6080 MHz [216] (disabled)
	...
```