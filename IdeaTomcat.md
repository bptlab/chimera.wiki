By configuring IDEA to directly deploy to Tomcat, you can start Chimera with one click and even debug the webapp.

First make sure that your environment is properly configured (i.e. you can build Chimera and deploy the webapp manually).

Then perform the following steps:

    Run > Edit Configurations ...
    Add New Configuration ('+' Button or Alt + Insert) > select "Tomcat Server" > local (If you can't immediately find Tomcat try to expand the additional items at the bottom of the list, if it's not there either then make sure you added the Web facet to the project)
    Fill the configuration form
        Under the 'Server' tab, enter a name and select your local tomcat instance
        Under the 'Deployment' tab, include the output artifact and set the path ("Application context") for the app

[BP 2015 > How to integrate IDEA and Tomcat > image2016-2-24 12:46:48.png] 	[BP 2015 > How to integrate IDEA and Tomcat > deploy.PNG]

4. You might need to pass the CATALINA environment variables, in case they are not defined, or if you have more than one tomcat instance:

![](https://bpt-lab.org/confluence/download/attachments/1442029/image2016-2-24%2012%3A46%3A48.png?version=1&modificationDate=1456314099000&api=v2)

5. Press OK to save the configuration.

 

When you start the Server in Debug mode afterwards, it will stop when reaching breakpoints.

 