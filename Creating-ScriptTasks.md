This wiki article describe how the behavior of BPMN script tasks is implemented in the chimera engine from a model exported from [Gryphon](https://github.com/bptlab/gryphon).

## Workflow

![Workflow](https://github.com/bptlab/chimera/blob/EdCM/docu/use%20cases/excersises/HowToDeploy.png )

1. Create your business model using the [Gryphon modeler](https://github.com/bptlab/gryphon)
1. Add a script task to your model and specify the required attributes (explanation of both can be found [below](#backend))
1. Deploy your model to Chimera
1. Create a new Java project or take an already existing project
1. Add the `chimera-scripttask-library.jar` as a dependency to your project. You can get that file from the local maven repository of Chimera located under `/src/main/resources/chimera-repository`
1. Create a Java class which implements `IChimeraDelegate`. Attention: Be aware of your specified classpath of step 2:
```java
import bpt.chimera.scripttasklibrary.IChimeraContext;
import bpt.chimera.scripttasklibrary.IChimeraDelegate;

public class SampleScriptTaskDelegate implements IChimeraDelegate {

    public void execute(IChimeraContext context) {
        // insert code to execute here
    }

}
```
7. Place your code in the `execute` method. You can access variables of Chimera by calling the context parameter.
1. Generate a jar file with the same name as given in Gryphon Modeler. You don't need to export the `chimera-scripttask-library.jar` as a dependency inside of it.
1. Copy it to the `webapps/Chimera-Resources/` folder of your tomcat server
1. Start your scenario and process your tasks automatically

***

## <a name="backend"></a>Backend

In order to specify the .jar and the delegate to be executed, we've added two new attributes to the Gryphon modeler:

![Attributes](https://github.com/bptlab/chimera/blob/EdCM/docu/use%20cases/excersises/gryphon_attributes.png )

* `Script Jar File` - Name of the jar file (with `.jar` suffix)
* `Script Task Class Path` - Classpath of the java class responsible for handling the script task

Both values are parsed and then stored in the database. When the script task gets enabled, Chimera will load the user implemented JARs, Java classes and will call the execute method. During execution, the `ScriptTaskExecutionBehavior` will obtain both attributes, `scripttaskjar` and `scripttaskclasspath`. Erros during this process are logged. The execute method is defined by an interface called IChimeraDelegate.

### IChimeraDelegate
```java
public interface IChimeraDelegate {

    void execute(IChimeraContext context);

}
```
IChimeraDelegate is as simple as it looks like. There is just one method, called `execute`, which is called during execution. For the sake of security, user implemented JAVA classes don't have direct access to the database. An interface called `IChimeraContext` connect both, database and Script Task code. 

### IChimeraContext
```java
public interface IChimeraContext {

    void log(String message);
    void logError(String message);

    Object getAttribute(String dataObjectName, String attributeName);
    void setAttribute(String dataObjectName, String attributeName, String value);

    int getActivityInstanceId();
    int getActivityId();

    String getActivityName();

    int getScenarioInstanceId();
    int getScenarioId();

    int getFragmentInstanceId();

}
```

Most valuable functions are `getAttributes` and `setAttribute` which allow modifying data classes of your model. Unfortunately, modifying self defined classes in your model isn't really supported yet. Scalar data types work as expected. Errors can easily logged using the `log` and the `logError` methods. This log is written to the usual Chimera log file located under `${Catalina.Home}/logs/chimera.log`. 
Other method are provided in order to obtain meta data about your current execution context, e.g. your fragment id.

***

## Architecture

![Architecture](https://github.com/bptlab/chimera/blob/EdCM/docu/use%20cases/excersises/Architecture.png )

***

### Notes

#### Script task library (local Maven repository)

We've found this [stackoverflow post](https://stackoverflow.com/questions/2229757/maven-add-a-dependency-to-a-jar-by-relative-path) which advise against adding a dependency with system scope. Therefore, we've added a local file-based Maven repository which is located under `/src/main/resources/chimera-repository`. This repository is registered in Chimeras `pom.xml`:
```xml
<repositories>
	<repository>
		<id>chimera-repository</id>
		<url>file://${basedir}/src/main/resources/chimera-repository</url>
	</repository>
</repositories>
```
New 3rd party JARs can be added as follows:
`mvn install:install-file -Dfile=<path-to-file> -DgroupId=<group-id> -DartifactId=<artifact-id> -Dversion=<version> -Dpackaging=<packaging>`. After that, you can add your dependency as usual, e.g.:
```xml
<dependency>
	<groupId>bpt.chimera.scripttasks</groupId>
	<artifactId>interfaces</artifactId>
	<version>1.0</version>
</dependency>
```
We highly recommend to add the whole Chimera project to the central maven repository. That would simplify the whole process for the customer, the implementer of a script task. 

#### Service Task vs. Script Task

An employee of the BPT chair has mentioned that this implementation is more about a service task instead of a script task. Both, service and script task, automatically execute code written by the modeler. Mostly, script tasks contain some lines of code and contain very easy statements like checking whether an object is set to a state or not. Service tasks contain more lines of code and can communicate with other systems (e.g. by calling APIs). 
We haven't renamed our implementation and kept the old names. But we are free for renaming if requested.

#### Inconsistent deployment process

Currently, the deployment process is inconsistent. You have to deploy your case model from Gryphon to Chimera using the built-in deployment function of Gryphon. In addition, you have to create a JAR file and put that file on your tomcat server. 
We recommend to simplify this process for the user. One opportunity is to download the case model as a json/xml file and put that into your JAR file. Then both, model and script tasks, can be loaded from the JAR file and the user only has one deployment path.

***

## Event-driven Case Management during Summer 2017

We have participated in the seminar Event-driven Case Management during summer 2017. Our goal was to model and implement a fragment based model which is about organizing and executing exercises for seminars and courses at our university. We have modeled our use case using the Gryphon modeler and executed it using the Chimera engine. During implementation we figured out that there is the lack of executing script tasks and started implementation of this feature. Our result is described in this wiki article. 

Here you can find our work results:

* a JSON file of a sample model implemented in Gryphon which can be deployed to Chimera engine, a sample jar file and the project for the execution of the script task - [download here](https://github.com/bptlab/chimera/raw/EdCM/docu/use%20cases/excersises/ScriptTaskExample.zip)
* the bpmn fragments and a signavio archive with the implemented models from the seminar - [download here](https://github.com/bptlab/chimera/raw/EdCM/docu/use%20cases/excersises/EdCM_UseCaseExcercises.zip)

***