This page is meant as an overview of setting up a VOLTTRON deployment which consists of one or more platforms collecting data and being managed by another platform running the VOLTTRON Central agent. High level instructions are included but for more details on each step, please see that section of the wiki.

# On all machines do the following:

## [Install required packages](DevelopmentPrerequisites)
* `sudo apt-get install build-essential python-dev openssl libssl-dev libevent-dev git`

## [Build the project](BuildingTheProject)
* Clone the repository and build using `python bootstrap.py`

VIP-Authentication
## Configuring Platform
* To make the platform available for remote platforms, edit or create a [config file](PlatformConfigFile) named `config` at the VOLTTRON home. By default, this is at: ~/.volttron
  * Add the following:
    
    `[volttron]`

    `vip-address=tcp://<IP-ADDRESS>:<PORT>`

* Run the platform once to create default directories and get the server key: `volttron -v`
    `2015-09-28 14:01:25,992 () volttron.platform.main INFO: public key: P3Y0rMT6-dH55xUO0mB2voY54pSzB4sIbN0ZyIjkQ1g`

* For exploring VOLTTRON ONLY
  * Turn off encryption and authorization with: `--developer-mode`
* Turn off encryption only:
  * To disable: truncate ~/.volttron/curve.key to a 0 size file: `truncate -s 0 $VOLTTRON_HOME/curve.key`

Remaining instructions assume you are running with encryption and authorization on
* Setup [PlatformAgent](PlatformAgent)

# On client platforms
* Setup [drivers](VOLTTRON-Drivers)
* Setup [Historian](VOLTTRON-Historians)

# On VOLTTRON Central platform
* Setup [VOLTTRON Central](VOLTTRON-Central)

* Register Platform
  * VC and target must have each other in auth.json
  * Edit VC config to make externally facing

# Troubleshooting:
* Check firewall rules
registering VC on VC: ipc://@/home/volttron/.volttron/run/vip.socket
Change password by putting pw hash in config file
Add remote ip address to config file