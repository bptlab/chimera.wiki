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
Chimera produces a log file `chimera.log` that is written in the `logs` folder of your tomcat application server. It often contains useful information for debugging.

Tomcat also produces several logs of its own. The most interesting one is `catalina.out`, because it contains information about server start-up.

#### Accessing logs in the Docker container


## Debugging with the IDE
Most IDEs offer a way to run software in a *debug mode* which allows to define breakpoints and inspect the objects. When the execution reaches a breakpoint, the IDE will show a special view, which allows to step through the code line by line and inspect the objects. 
