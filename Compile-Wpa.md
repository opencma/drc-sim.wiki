# Dependencies

`apt install libssl-dev libnl-genl-3-dev gcc make`

# Get source

`git clone https://github.com/rolandoislas/drc-hostap.git`

# Modify Config

```
cd drc-hostap/wpa_supplicant && \
cp ../conf/wpa_supplicant.config ./.config
```

# Make

`make`

# Install
```
cp wpa_supplicant /usr/local/bin/wpa_supplicant_drc && \
cp wpa_cli /usr/local/bin/wpa_cli_drc
```