The VOLTTRON project includes a bootstrap script which automatically downloads dependencies and builds VOLTTRON. The script also creates a Python virtual environment for use by the project which can be activated after bootsraping with ". env/bin/activate". This activated Python virtual environment should be used for subsequent bootstraps whenever there are significant changes. The system's Python need only be used on the initial bootstrap.

Before bootstrapping, ensure the [required packages](DevelopmentPrerequisites "wikilink") are installed. If you intend to develop in Eclipse, we recommend creating the work directory: \~/git or \~/workspace. Then run the following commands in the work directory:

- git clone <https://github.com/VOLTTRON/volttron>
- cd volttron
- python2.7 bootstrap.py

Note: Some packages (especially numpy) can be very verbose when they install. Please wait for the wall of text to finish.

To test that installation worked, start up the platform in verbose mode and set a log file:

- Activate the paltform: `. env/bin/activate` or `source env/bin/activate`
- Start the platform `volttron -vv -l volttron.log&`
- If it starts with no errors, then your setup is correct
- If you are developing in Eclipse, you should update the Python path at this point. See: [EclipseDevEnvironment](EclipseDevEnvironment "wikilink")

Note: The default working directory is ~/.volttron. The default directory for creation of agent packages is /tmp/volttron_wheels

To test agent deployment and messaging, build and deploy ListenerAgent. From the volttron directory:

- Activate the paltform (if not already activated): `. env/bin/activate` or `source env/bin/activate`
- Package the agent: `volttron-pkg package Agents/ListenerAgent`
- Set the config file: ```sh 
volttron-pkg configure /tmp/volttron_wheels/listeneragent-0.1-py2-none-any.whl Agents/ListenerAgent/config
```
- Install agent into platform (with platform running): ```sh 
volttron-ctl install /tmp/volttron_wheels/listeneragent-0.1-py2-none-any.whl
```
- Start the agent: `volttron-ctl start --name listeneragent-0.1`
- Check status: `volttron-ctl status`
- Note the uuid
- Check that Listener is publishing heartbeat message: `cat volttron.log`
- Stop the agent with: `volttron-ctl stop --name listeneragent-0.1` or with `volttron-ctl stop <uuid>`

See [Speeding Up VOLTTRON Builds](Speeding-Builds "wikilink") for information on improving VOLTTRON build times.