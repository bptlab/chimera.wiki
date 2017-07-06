This wiki article will describe how the behavior of BPMN ScriptTasks can be implemented in a Model exported from [Gryphon](https://github.com/bptlab/gryphon).

***

## Context Class

The communication of the java class with the chimera engine is implemented through a context class.
The user has only restricted access to the functions of chimera.

_Diagram here_

***

## Architecture

_Here we can add a diagram of our architecture (with jar files)_

***

## Backend

When executing the script task in the chimera engine, chimera will look up the `scripttaskjar` attribute fo find the jar file. Then it will
If the ScriptTask changes to the running state, the ...

### IChimeraDelegate
```java
public interface IChimeraDelegate {

    void execute(IChimeraContext context);

}
```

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

## Workflow

**Workflow will follow.**