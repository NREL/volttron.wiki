##Introduction
All Voltton drivers are implemented through the [Master Driver Agent](Master-Driver-Agent) and are technically sub-agents running in the same process as the [Master Driver Agent](Master-Driver-Agent). Each of these driver sub-agents is responsible for creating an interface to a single device. Creating that interface is facilitated by an instance of an interface class. Currently there are two interface classes included: [Modbus](Modbus-Driver) and [BACnet](BACnet-Driver). 

##Existing Drivers
In the directory for the Master Driver Agent you'll see a directory called interfaces:

    ├── master_driver
    │   ├── agent.py
    │   ├── driver.py
    │   ├── __init__.py
    │   ├── interfaces
    │   │   ├── __init__.py
    │   │   ├── bacnet.py
    │   │   └── modbus.py
    │   └── socket_lock.py
    ├── master-driver.agent
    └── setup.py

The files bacnet.py and modbus.py implement the interface class for each respective protocol. (The BACnet interface is mostly just a pass-though to the [BACnet Proxy Agent](BACnet-Proxy-Agent), but the Modbus interface is self contained.)

Looking at those two files is a good introduction into how they work.

##Interface Basics
A complete interface consists of two parts: One or more register classes and the interface class.

###Register Class
The Base Interface class uses a Register class to describe the registers of a device to the driver sub-agent. This class is commonly sub-classed to store protocol specific information for the interface class to use. For example, the BACnet interface uses a sub-classed base register to store the instance number, object type, and property name of the point on the device represented by the register class.

The register class contains the following attributes:

- read_only - True or False
- register_type - "bit" or "byte", used by the driver sub-agent to help deduce some meta data about the point. 
- point_name - Name of the point on the device. Used by the base interface for reference.
- units - units of the value, meta data for the driver
- description - meta data for the driver
- python_type - python type of the point, used to produce meta data.



