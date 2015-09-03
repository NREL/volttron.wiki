## Introduction ##
The Master Driver Agent is linchpin for communicating with devices in Volttron. It replaces the functionality of sMap from Volttron 2.0 and separates device communication from the process recording device data in a database. Recording device data to a database is now handled by a [Historian Agent](Historian-Agent).

The Master Driver Agent is configured and deployed in a manner similar to any other agent (TODO: insert link to Agent deployment howto).

## Configuration ##
The configuration consists a list of device configuration files to load at startup. 

    {
        "agentid": "master_driver",
        "driver_config_list": [
               "/home/kyle/configs/test_bacnet1.config",  
               "/home/kyle/configs/test_bacnet2.config",
               "/home/kyle/configs/test_modbus1.config"
    }