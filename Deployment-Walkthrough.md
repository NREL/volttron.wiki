On all machines:

* Clone the repository
* Build the project
* For exploring VOLTTRON ONLY
  * Turn off encryption and authorization with: `--developer-mode`
* Turn off encryption only:
  * To disable: truncate ~/.volttron/curve.key to a 0 size file: `truncate -s 0 $VOLTTRON_HOME/curve.key`

Remaining instructions assume you are running with encryption and authorization on
* Run once to get the server key and make a note of this: `volttron -v`

    2015-09-28 14:01:25,992 () volttron.platform.main INFO: public key: P3Y0rMT6-dH55xUO0mB2voY54pSzB4sIbN0ZyIjkQ1g


* Setup drivers
* Setup Historian
* Setup PlatformAgent
* Setup VOLTTRON Central
* Register Platform
  * VC and target must have each other in auth.json
Edit VC config to make externally facing
Check firewall rules
registering VC on VC: ipc://@/home/volttron/.volttron/run/vip.socket
Change password by putting pw hash in config file
Add remote ip address to config file
