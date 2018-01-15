# Using the automated installer script
# NOTE: THIS GUIDE IS WRITTEN TO SUPPORT UBUNTU 14.04. PLEASE USE WITH OTHER OS's AT YOUR OWN RISK!

## NOTE 2: I have also added a tutorial on building your own CoWFC server. More info on this later.

# Setting up polaris-'s DWC server

Grab a copy of the installer script:

    wget https://raw.githubusercontent.com/kyle95wm/dwc_network_installer/master/install.sh

Flag the script as executable:

    chmod +x install.sh

And run the script:

    sudo ./install.sh

Note: The script needs to run as root, as it has the capability to install various software necessary to run the server. It must also be run in your pwd (present working directory) otherwise the script will not let you run it. Your OS must support apt as a package manager for the script to run as well.

Note: Before attempting to run the master_server.py do an "ls -l" outside of the directory "dwc_network_server_emulator" and see if the git is being owned by root. If it IS you'll have to change this so that it is owned by you by typing:

    sudo chown yourusername:yourusername dwc_network_server_emulator/ -R

What this will do is recursively make every file inside of that directory owned by you and the group you're in (usually your username)

NOTE 2: The script is being maintained by me (kyle95wm) so please go to the dwc_network_installer repo and post any issues you may have, or suggestions for new enhancements to the script.

# Setting up the CoWFC fork

The CoWFC fork runs slightly older code than the main repository. There are plans in the distant future to update the CoWFC code to a later version which will be PEP8 complient.

What sets this fork apart from the others is, there is a real admin interface with HTML5 template, as well as an actual website. There will be no manual install instructions here, however you can build your own instance by running the following command:

`mkdir /var/www ; cd /var/www && wget https://raw.githubusercontent.com/kyle95wm/cowfc_installer/master/cowfc.sh && chmod +x cowfc.sh && ./cowfc.sh`

** The script must run as root. If for whatever reason you forget to do this, there are safeguards put in place to ensure that the script runs as root no matter what.

** Please note, the script for CoWFC MUST be run on Ubuntu 14.04 or 16.04 for this to work.
Your server will update the list of packages. You will be prompted to press enter, at the part where you add the PHP 7.1 repository.

You will notice your server reboots shortly after this. Wait for your server to come back up, and then run the following command:
`cd /var/www && ./cowfc.sh`

The install will continue. Follow all instructions. Your server will reboot again after this.

When the server comes back up, run the following command:
`chmod 777 /var/www/dwc_network_server_emulator -R`

You are done!