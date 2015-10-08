The only thing that is necessary to create a VOLTTRON agent is a text editor and the shell.  However, we have found the Eclipse Development Environment (IDE) to be a valuable tool for helping to develop VOLTTRON agents.  You can obtain the latest (MARS as fo 10/7/15) from <http://www.eclipse.org/>.  Once downloaded the [PyDev Plugin](#pydev-plugin) is a valuable tool for executing the platform as well as debugging agent code.  

- [Install PyDev Plugin](#pydev-plugin)
- [Clone the VOLTTRON Source](#cloning-the-source-code)
- [Build VOLTTRON](#build-volttron)
- [Link Eclipse to VOLTTRON Python Environment](#linking-eclipse-and-the-volttron-python-environment)
- [Make Project a PyDev Project](#make-project-a-pydev-project)
- [Testing the Installation](#testing-the-installation)
  - [Execute VOLTTRON Through Shell](#execute-volttron-platform-from-shell)
  - [Execute VOLTTRON Through Eclipse](#execute-volttron-platform-from-eclipse)
  - [Start a ListenerAgent](#start-a-listeneragent)

## PyDev Plugin
Installing the PyDev plugin from the Eclipse Market place There is a python plugin for eclipse that makes development much easier.  Install it from the eclipse marketplace.

![Help -> Eclipse Marketplace... ](files/eclipse-marketplace.png)

![Click Install](files/eclipse-marketplace2.png)

## Cloning the Source Code

The VOLTTRON code is stored in a git repository.  Eclipse (Luna and Mars) come with a git plugin out of the box.  For other versions the plugin is available for Eclipse that makes development more convenient (note: you must have Git [already installed](VOLTTRON Prerequisites "wikilink") on the system and have [ built VOLTTRON](Building-VOLTTRON "wikilink")):

If your version of Eclipse does not have the marketplace follow these [[instructions|Manual-Plugin-Install]].

The project can now be checked out from the repository into Eclipse.

1. Open the Git view
![Select Git view](files/git-view.png)

1. Clone a Git Repository
![Clone existing repo](files/clone-existing.png)

1. Fill out the URI: https://github.com/VOLTTRON/volttron
![Clone existing repo](files/select-repo.png)

1. Select 3.x branch for latest release (**master for latest stable version**)
![Clone existing repo](files/select-branch.png)

1. Import the cloned repository as a general project
![Import project](files/import-project.png)

1. Pick a project name (default volttron) and hit Finish
![Finish import](files/finish-import.png)

1. Switch to the PyDev perspective

## Build VOLTTRON
Continue the setup process by opening a command shell.  Make the current directory the root of your cloned VOLTTRON directory.  Follow the instructions in our [Building VOLTTRON](Building-VOLTTRON) section of the wiki and then continue below.

## Linking Eclipse and the VOLTTRON Python Environment
From the Eclipse IDE right click on the project name and select Refresh so eclipse will be aware of the file system changes.  The next step will define the python version that PyDev will use for VOLTTRON

1. Choose Window - \> Preferences
1. Expand the PyDev tree
1. Select Interpreters - \> Python Interpreter
1. Click New
1. Click Browse and browse to the pydev-python file located in scripts directory off of the volttron source
1. Click Ok
![Pick Python](files/pick-python.png)

1. Select All, then uncheck the VOLTTRON root like the picture below
![Pick Python](files/select-path.png)

1. Click Ok

* **You may need redo this stage after platform updates**

## Make Project a PyDev Project
1. In the Project/PackageExplorer view on the left, right-click on the project, PyDev-\> Set as PyDev Project
1. Switch to the PyDev perspective (if it has not already switched), Window -\> Open Perspective -\> PyDev
![Pick Python](files/set-as-pydev.png)

Eclipse should now be configured to use the project's environment.

## Testing the Installation
In order to test the installation the VOLTTRON platform must be running.  You can do this either through [the shell](#execute-volttron-platform-from-shell) or [through Eclipse](#execute-volttron-platform-from-eclipse).

### Execute VOLTTRON Platform from Shell
1. Open a console and cd into the root of the volttron repository.
1. Execute 
    . env/bin/activate
1. Execute
    volttron -vv --developer-mode
![Execute VOLTTRON in Shell](files/volttron-console.png)

You now have a running VOLTTRON logging to standard out.  The next step to verifying the installation is to [start a listeneragent](#start-a-listeneragent).

### Execute VOLTTRON Platform from Eclipse
1. Click Run -\> Run Configuration from the Eclipse Main Menu
1. Click the New Launch Configuration button 
![New Launch Configuration](files/new-python-run.png)

1. Change the name and select the main module volttron/platform/main.py
![Main Module](files/volttron-pick-main.png)

1. Click the Arguments Tab add '-vv --developer-mode' as in the following image.
 - Change Working Directory to Default
![Arguments](files/volttron-main-args.png)

1. Click Run.  The following image displays the output of a successfully started platform
![Successful Start](files/run-results.png)

### Start a ListenerAgent
The listener agent will listen to the message bus for any published messages.  It will also publish a heartbeat message ever 10 seconds (by default).

Create a new run configuration entry for the listener agent.

1. In the Package Explorer view, open examples -\> ListenerAgent --\> listener
1. Righ-click on agent.py and select Run As -\> Python Run (this will create a run configuration but fail)
1. On the menu bar, pick Run -\> Run Configurations...
1. Under Python Run pick "volttron agent.py"
1. Click on the Arguments tab
 - Change Working Directory to Default
1. In the Environment tab, click new set the variable to AGENT_CONFIG with the value of /home/\<USER\>/git/volttron/examples/ListenerAgent/config
![Pick Python](files/listener-all-vars.png)
1. Click Run, this launches the agent

You should see the agent start to publish and receive its own heartbeat message in the console.