### Local Deyploment with Maven

Chimera is **configured by properties** in the file `config.properties` in the main folder. Most importantly it specifies the credentials for your database. This file is copied by maven from `src/main/resources/config_template.properties` if it does not exist in the main folder. This will happen for the first build, and whenever the file is deleted. While copying, maven also applies _filtering_, i.e. it replaces variables, e.g. `${db.schema}` by their values, which are either provided as command line parameter to maven (`-Ddb.schema=chimeradb`) or default values taken from the pom.xml.
**Configuration happens during build time: the (adapted) config file is packaged into the war file. Therefore, a changed configuration requires to re-built and re-deploy the Chimera engine.**


The following example builds Chimera and configures it with the default values. In most cases, just the username and password need to be provided. 

    mvn install -Ddb.user=chimera -Ddb.password=bp2015 -Ddb.schema=chimeradb -Ddb.url=jdbc:mysql://localhost:3306/chimeradb -Ddb.test.schema=chimeradb_test -Ddb.test.url=jdbc:mysql://localhost:3306/chimeradb_test

`log4j.properties` contains the **logging properties**, i.e. to what file the logs should be written, and what and how log entries are displayed. Per default Chimera logs to `chimera.log` in the tomcat logs directory (e.g. `/usr/local/apache-tomcat-7.0.XX/logs`).

The **database schema** is defined by the files `src/main/resources/JEngineV2_schema.sql` resp. `src/main/resources/JEngineV2_schema_jenkins.sql`. If there is an updated `schema.version` property in the pom.xml the database schema is dropped and created by one of the files.
**TODO: Difference between those two sql files**

### Configuration for Remote Deployment

The situation is different when deploying Chimera to a remote machine,
e.g. the development server 113.These builds are performed by the
Jenkins CI system using the remote profile and parameters for the maven
build.

#### One database per Jenkins job

Because multiple instances of the Chimera instance can run on one
server, e.g. one instance for the dev branch and another for the master
branch, each instance has to use its own database. To this end Jenkins
appends the \$JOB\_NAME to the schema name when creating a database on
the remote server (or checking whether it exists).

#### Properties template & Maven paramters

The file `src/main/resources/config_template.properties` contains
placeholders / variables that are replaced during the maven build
process with the values of that variables. Jenkins provides these
parameters to the Maven call with the right values for the remote server
the engine is deployed to.

#### The remote profile

The pom.xml defines a profile `remote` which is used by the Jenkins job
`ChimeraDev` that deploys the Chimera engine onto the development server
113. This profile configures the maven-ant-plugin to rename the file
target/classes/config\_template.properties to
target/classes/config.properties before packaging (i.e. the process of
generating the war file). At this time the variables have already been
filtered by maven, i.e. the properties in the file have the correct
values.

You can read more about build profiles here:
<https://maven.apache.org/guides/introduction/introduction-to-profiles.html>

#### Jenkins' Maven settings
Jenkins manages a settings file that can be used in maven builds. This file contains credentials and the deploy path for tomcat.

### Deployment with Docker
**Todo**