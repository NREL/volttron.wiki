In order to make repetitive tasks less repetitive the volttron team has create several scripts in order to help.  These tasks are available in the scripts directory.  

The scripts/core directory contains scripts that are meant to be included in other scripts.  The following are the core scripts for documentation.

* `scripts/core/make-listener` can be modified for any agent and make it one command to stop, remove, build, install, configure, tag, start, and (optionally) enable an agent for autostart. Fill out the script with the location of the agent source, config file, and tag name. The optional parameter `enable` can be passed to the `make-agent` script to set the agent to autostart with the platform.

* `scripts/score/pack-install.sh` takes the agent source directory, config file, and tag name. It will then build, configure, and install the agent using the supplied tag.

* `make-listener-enc-auth` is similar to make-listener but uses [encryption and authentication](VIP-Authentication). Note: for local