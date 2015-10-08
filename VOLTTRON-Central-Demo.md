After [building VOLTTRON](Building-VOLTTRON), open a shell with the current directory the root of the volttron repository.  Activate the shell 

    . env/bin/activate

execute the script

    ./volttron/scripts/management-service-demo/run-demo

Upon completion a browser window should be opened with a login prompt and the shell should look like the following image.

!![Run VC Demo](files/vc-run-demo.png)

1. Log into the front page using credentials admin/admin. 
1. From the console window copy the first platform address from the shell.
1. In the upper right of the browser window, click Platforms, then click Register Platform.
![Register New Platform](files/register-new-platform-authorization.png)
* Open another tab to: http://localhost:8080/register-platforms.html
* Paste the token into Auth Token
* Click Register Platform 1, 2, and 3
 * Go back to the first page, the platforms should now be listed

### Login
To login to the Management Platform, navigate in a browser to localhost:8080, and enter the username and password on the login screen.
![Login Screen](files/login-screen.png)

### Logout
To logout of the Management Platform, click the link at the top right of the screen.
![Logout Button](files/logout-button.png)

## Platforms Screen
This screen lists the registered VOLTTRON Platforms, and allows new platforms to be registered by clicking the button in the top right corner of the screen. This includes the Platform UID as well as the number of agents running, stopped and installed on each platform.
![Platforms](files/platforms.png)

### Register new Platform
To register a new VOLTTRON Platform, click the Button in the corner of the screen. You will need to provide a name and the IP address of the VOLTTRON Platform.
![Register Platform Information](files/register-new-platform.png)

### Deregister Platform
To deregister a VOLTTRON Platform, click on the ‘X’ at the far right of the platform display. 

## Platform View
Use the Platform View to manage a specific VOLTTRON Platform. This includes installing agents, start/stop agents, and configuring charts.
![Platform Screen](files/platform-default.png)

### Install Agent
To install a new agent, all you need is the agent’s wheel file. Click on the button  To upload the wheel file used to install the agent.

### Start/Stop Agents
To Start or Stop an Agent, click on the button as shown in the figure. If the agent is running, its PID will be displayed.
![Start Agent Button](files/start-agent.png)

### Add Chart
To add a chart, click the Add Chart button. You will need to provide the published topic the chart pulls data from. You may also select refresh interval and chart type as well as pin the chart to the dashboard.
![Add Chart Screen](files/add-chart.png)

### Edit Chart
To edit a chart, click the edit chart button. You will get a popup window of settings for the chart, as shown in the figure. To pin the chart to the dashboard select the checkbox. 
![Edit Chart Screen](files/edit-chart.png)
