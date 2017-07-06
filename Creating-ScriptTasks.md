This wiki article will describe how the behavior of BPMN ScriptTasks can be implemented in the chimera engine from a model exported from [Gryphon](https://github.com/bptlab/gryphon).

***

## Backend

In the Gryphon modeler there were added two new attributes to the script task as seen below.

![Architecture](https://github.com/bptlab/chimera/blob/EdCM-ScriptTasks/docu/use%20cases/excersises/gryphon/gryphon_attributes.png)

* `Script Jar File` - Name of the jar file (with `.jar` suffix)
* `Script Task Class Path` - Classpath of the java class responsible for handling the script task

TEXT TO ADD

### IChimeraDelegate
```java
public interface IChimeraDelegate {

    void execute(IChimeraContext context);

}
```

When executing the script task in the chimera engine, the `ScriptTaskExecutionBehavior` class will be called. It will collect the `scripttaskjar` and `scripttaskclasspath` attributes in the xml file of the
scenario and after that will lookup the jar file and the class inside of it. If any error occured in the meantime, this will be logged as an error in the log file.

Because of security reasons, the written delegate of the script task should only have restricted access to the functionality of the chimera engine.
That's why there was implemented a context class.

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

Then it will invoke the `execute` method in this java class and run the code. After that it will terminate automatically.

***

## Architecture

_Here we can add a diagram of our architecture (with jar files)_

***

### Notes

This [stackoverflow](https://stackoverflow.com/questions/2229757/maven-add-a-dependency-to-a-jar-by-relative-path) post mentions, that the should include the .jar file another way.



## Workflow

**Workflow will follow.**

1. Create a model in Gryphon Modeler with a script task.
2. Fill in the attributes of the script task.
3. Deploy the gryphon project to Chimera.
4. Create a new java project or take an already existing project.
5. Add the `chimera-scripttask-library.jar` as a dependency to your project
6. Create a new java class with the same classpath as given in Gryphon Modeler
7. Let the class implement from `IChimeraDelegate`. It should now look like this:

```java
import bpt.chimera.scripttasklibrary.IChimeraContext;
import bpt.chimera.scripttasklibrary.IChimeraDelegate;

public class SampleScriptTaskDelegate implements IChimeraDelegate {

    public void execute(IChimeraContext context) {
        // insert code to execute here
    }

}
```

8. Place your code in the `execute` method
9. Generate a jar file with the same name as given in Gryphon Modeler. You don't need to export the `chimera-scripttask-library.jar` as a dependency inside of it.
10. Copy it to the `webapps/Chimera-Resources/` folder of your tomcat server
11. Start the scenario in the chimera engine and the script task will be executed.

***

## Use Case: exercise operation

Nowadays the excercises in lectures runs almost the same. The students gets them from tutors, work on them and hand them in before the tutors correct them. In order to standardize and automate the process using the [Chimera Engine](https://github.com/bptlab/chimera) and [Gryphon Modeler](https://github.com/bptlab/gryphon), students colloborate with experts from the BPT Chair during the seminar "Event-driven Case Management" in 2017.

### Case Model

"IMAGE OF CASE MODEL"

***