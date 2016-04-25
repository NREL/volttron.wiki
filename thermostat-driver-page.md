Welcome to the nrel/volttron wiki!


== Requirements ==
Communicating the radtiothermostat requires that the [RadioThermostatDriverRelayAgent](https://github.com/NREL/volttron/tree/develop/applications/nrel/agents/RadioThermostatDriverRelayAgent) is configured and running. All device communication happens through this agent. Starting the Master Driver Agent before the  RadioThermostatDriverRelayAgent may cause device communication to fail. 

== Configuring radiothermostat driver ==
The configuration is broken into two parts. The general driver configuration and the registry config. Information about the general driver config can be found here ->[[MasterDriver-Config](https://github.com/VOLTTRON/volttron/wiki/Master-Driver-Agent#configuration)]. 

== Registry Configuration ==

The device type specific configuration of the Thermostat driver takes place in a CSV file specified in the driver configuration file. An example file can be found here -> [thermostat_points.csv](https://github.com/NREL/volttron/blob/develop/services/core/MasterDriverAgent/master_driver/thermostat_points.csv) 

The CSV file should be comma delimited. An Excel spreadsheet converted to CSV should work fine, even with commas in the data.

The CSV file requires a header line with the following columns labeled in any order (without quotes):

=== Volttron Point Name ===
The name to used access the point. References to this point will use this name.

=== Units ===
Used for meta data when creating point information on the historian.

=== Writable ===
Either TRUE or FALSE. Determines if the point can be written to. If TRUE an actuation point will be created in addition to the normal point representing periodically scraped data. Only points labeled TRUE can be accessed through the [[ActuatorAgent]]. Incorrectly labeled points will cause an error to be returned if the user attempts to write to the point. 

=== Default ===
Default values for the points on the device
