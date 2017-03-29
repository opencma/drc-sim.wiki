**The install script supports only Debian based OSes at this time.**

If for some reason there is an issue with an install on a Debian based OS, post it to the [issue tracker](https://github.com/rolandoislas/drc-sim/issues).

# Easiest Install

The following command downloads and executes the script directly.

`curl -s https://raw.githubusercontent.com/rolandoislas/drc-sim/master/install.sh | sudo bash -s master`

To test new and possibly unstable changes install from the `develop` branch.

`curl -s https://raw.githubusercontent.com/rolandoislas/drc-sim/develop/install.sh | sudo bash -s develop`

# Easy Install

While still easy, it's not a single line. It is, however, a good idea to read the script that is about to be executed with root privileges.

```
wget https://raw.githubusercontent.com/rolandoislas/drc-sim/master/install.sh
vim install.sh
sudo bash ./install.sh
```
# Post Install

Now onto [[connecting]].