A virtualenv will allow you to install python packages that will be separate from system and other virtualenv packages.
This is useful for maintaining program specific dependencies.

# Install virtualenv

`python2 -m pip install virtualenv`

# Create Virtualenv

This will create a virtual environment in the directory you specify.

`python2 -m virtualenv /path/to/virtualenv/directory`

# Activate Virtualenv

<pre>source /path/to/virtualenv/directory/<b>bin/activate</b></pre>

You can now [[install|Install#install-drc-sim]] drc-sim into the virtualenv.