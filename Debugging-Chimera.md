# Debugging Guide
This guide gives you hints how to debug the code if something unexpected happens.

## What just happened?
**First, think clearly about the error and be as structured as possible when debugging!**
> :bulb: It often helps to take notes during debugging, writing down your hypotheses and assumptions. This way you can check them one by one and cross out hypotheses you rejected.
- What behavior did you expect (*e.g. the activity terminates when I click on the 'terminate' button*)?
- What happened instead (*e.g. the activity is still in the 'running' column*)?
- Can you reproduce the error? In what circumstances does it occur?
- Is there an error message? For frontend errors use the developer tools of your browser, especially the Javascript console and the network monitor. 
- Read the error message and try to make sense of it (do not worry, you will get better at this :wink:)
- Which component could be responsible for the error?
- Come up with a plan how you can test the components

## Check the log
Chimera produces a log file `chimera.log` that is written in the `logs` folder of your tomcat application server. It often contains useful information for debugging. If you find log entries that do not mention the component which produces them, log entries that are meaningless or hard to understand, or components which do not log at all, you should change the code to improve logging and ease development for yourself and others.

Tomcat also produces several logs of its own. The most interesting one is `catalina.out`, because it contains information about server start-up. When tomcat is started it will load the Chimera application, at which stage errors can occur. You will find messages for those errors in the `catalina.out` log file.
> :bulb: To check for errors that occur at startup of Tomcat, you should first shutdown Tomcat, start `tail -f catalina.out`, which will display changes to the log file on your console, and then startup Tomcat again.

#### Accessing logs in the Docker container
If you deployed Chimera to a Docker container you need to use the `docker exec -i -t <container_id> bash` command to open a console inside the container. From there you can navigate to the `logs` folder of Tomcat and access the logs.

## Debugging with the IDE
Most IDEs offer a way to run software in a *debug mode* which allows to define breakpoints and inspect the objects. When the execution reaches a breakpoint, execution stops and the IDE will show a special view, which allows to step through the code line by line and inspect the objects. This is the best way to debug, but it requires some configuration of your IDE.

### Debugging with Eclipse
You can configure Eclipse to deploy the Chimera application from your IDE directly to Tomcat. This will also allow you to start Chimera in debug mode. First make sure that your environment is properly configured, i.e. you can build Chimera and deploy the application manually to Tomcat. Then perform the following steps:
1. Open the servers view by going to `Window > Show views... > Servers`
1. Right-click in the servers view and select `New > Server` from the context menu
1. Fill the configuration form, you will need to select the location of your Tomcat installation
1. The next step will allow you to specify which projects should run on the Tomcat server. If your project does not appear in the list, you need to enable the *dynamic web module facet* in the project's properties (search for *Project facets*).
1. Now you should be able to right-click on the Tomcat server in the servers view and start it in debug mode.

### Debugging with IntelliJ IDEA
By configuring IDEA to directly deploy to Tomcat, you can start Chimera with one click and even debug the application.
First make sure that your environment is properly configured, i.e. you can build Chimera and deploy the application manually to Tomcat. Then perform the following steps:
1. Add the "Web facet" to the project if you have not done so already
1. Run > Edit Configurations ...
1. Add New Configuration ('+' Button or Alt + Insert) > select "Tomcat Server" > local (If you can't immediately find Tomcat try to expand the additional items at the bottom of the list)
1. Fill the configuration form
    * Under the 'Server' tab, enter a name and select your local tomcat instance
    * Under the 'Deployment' tab, include the output artifact and set the path ("Application context") for the app
1. You might need to pass the CATALINA environment variables, in case they are not defined, or if you have more than one tomcat instance
1. Press OK to save the configuration.
You should now be able to start Chimera in the debug mode.