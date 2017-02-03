This install guide is for Debian for Ubuntu see [[Install - Ubuntu]].

# Dependencies

Log in as root and install via `apt`.

## Backend

### wpa_supplicant_drc and wpa_cli_drc

You may need to [[compile wpa]] supplicant and cli if there is not a compatible package available to you [on this repo](https://packagecloud.io/rolandoislas/drc-sim).

#### Adding repo to system

Using this method will allow updates to the wpa tools and allow you to install via apt.

`apt install curl`

`curl -s https://packagecloud.io/install/repositories/rolandoislas/drc-sim/script.deb.sh | bash`

`apt update && apt install wpasupplicant-drc`

#### Installing deb with dpkg

Download the deb package you wish to install and run the following as root (replace the path with the real one):

`dpkg -i /path/to/pacakage.deb && apt-get install -f`

### apt

```
apt install \
python2.7 python2.7-dev python-pip libffi-dev zlib1g-dev libjpeg62-turbo-dev net-tools wireless-tools sysvinit-utils \
psmisc
```

## Frontend
\# -- // . ; TODO


## Optional (QoL):

`git`

# Getting drc-sim

`git clone https://github.com/rolandoislas/drc-sim.git`

or

Download an [archive](https://github.com/rolandoislas/drc-sim/archive/master.zip) of the repo and extract.

# Install drc-sim

Change to the root directory of drc-sim. It should contain `setup.py`. If you are not using a virtualenv run this as root.

`python2 setup.py install`