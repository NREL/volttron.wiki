The only thing that is necessary to create a VOLTTRON agent is a text editor and the shell.  However, we have found the Eclipse Development Environment (IDE) to be a valuable tool for helping to develop VOLTTRON agents.  You can obtain the latest (MARS as fo 10/7/15) from <http://www.eclipse.org/>.  Once downloaded the [PyDev Plugin](#pydev-plugin) is a valuable tool for executing the platform as well as debugging agent code.  

- [Install PyDev Plugin](#pydev-plugin)
- [Clone the VOLTTRON Source](#cloning-the-source-code)

## PyDev Plugin
Installing the PyDev plugin from the Eclipse Market place There is a python plugin for eclipse that makes development much easier.  Install it from the eclipse marketplace.

![Help -> Eclipse Marketplace... ](files/eclipse-marketplace.png)

![Click Install](files/eclipse-marketplace2.png)

## Cloning the Source Code

The VOLTTRON code is stored in a git repository.  Eclipse (Luna and Mars) come with a git plugin out of the box.  For other versions the plugin is available for Eclipse that makes development more convenient (note: you must have Git [already installed](DevelopmentPrerequisites "wikilink") on the system and have [ built the project](Building-VOLTTRON "wikilink")):

If your version of Eclipse has the Eclipse Marketplace, find and install EGit and PyDev. If your version of Eclipse does not have the marketplace follow these [[instructions|Manual-Plugin-Install]].

The project can now be checked out from the repository into Eclipse.

* Open the Git 1. view
![Select Git view](files/git-view.png)
* Clone a Git Repository
![Clone existing repo](files/clone-existing.png)
* Fill out the URI: https://github.com/VOLTTRON/volttron
![Clone existing repo](files/select-repo.png)
* **Select the 2.x branch**
![Clone existing repo](files/select-branch.png)
* Import the cloned repository as a general project
![Import project](files/import-project.png)
* Pick a project name (default volttron) and hit Finish
![Finish import](files/finish-import.png)
* Switch to the PyDev perspective

-   The project must now be built outside Eclipse. Please follow the directions [ here](BuildingTheProject "wikilink") and skip the git clone portion.
-   Right-click on the project name and select Refresh so that Eclipse will pickup the filesystem changes
-   PyDev must now be pointed at the correct version of Python.
    -   Window-\> Preferences
    -   Expand PyDev
    -   Select Interpreter-Python

![Finish import](files/setup-python.png)

    -   Hit New
    -   Hit Browse and browse to the Python in the env/bin directory of the volttron project. Then hit Ok

![Pick Python](files/pick-python.png)

    -   Select All, then Hit Ok
![Pick Python](files/confirm-python.png)
    -   You may need to redo this after a platform update and buildout
-   In the Project/PackageExplorer view on the left, right-click on the project, PyDev-\> Set as PyDev Project
-   Switch to the PyDev perspective (if it has not already switched), Window -\> Open Perspective -\> PyDev
![Pick Python](files/set-as-pydev.png)
Eclipse should now be configured to use the project's environment.

To test the installation:

-   Setup a run configuration for the platform
    -   In the Package Explorer view, open the env/bin folder
    -   Create a new Run Configuration
    -   On the menu bar, pick Run -\> Run Configurations...
    -   Create a new configuration and choose env/bin/volttron for the Main Module
![Pick Python](files/volttron-pick-main.png)
    -   Click on the Argument tab
    -   Change Working Directory to Default
    -   Click Run, this launches the platform. If the run does not succeed, click the all stop icon (two red boxes overlaid) on the console and then retry.
-   Setup a run configuration for the ListenerAgent
    -   In the Package Explorer view, open Agents -\> ListenerAgent --\> listener
    -   Righ-click on agent.py and select Run As -\> Python Run (this will create a run configuration but fail)
    -   On the menu bar, pick Run -\> Run Configurations...
    -   Under Python Run pick "volttron agent.py"
    -   Click on the Arguments tab
    -   Change Working Directory to Default
    -   In the Environment tab, add
       - AGENT_CONFIG = /home/\<USER\>/git/volttron/Agents/ListenerAgent/config
       - AGENT_PUB_ADDR = ipc:///home/\<USER\>/.volttron/run/publish
       - AGENT_SUB_ADDR = ipc:///home/\<USER\>/.volttron/run/subscribe
![Pick Python](files/listener-set-vars.png)
![Pick Python](files/listener-all-vars.png)
    -   Click Run, this launches the agent
    -   You should see the agent start to publish and receive its own heartbeat message