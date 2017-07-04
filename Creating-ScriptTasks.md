This wiki article will describe how the behavior of BPMN ScriptTasks can be implemented in a Model exported from [Gryphon](https://github.com/bptlab/gryphon).

***

## Context Class

The communication of the java class with the chimera engine is implemented through a context class.
The user has only restricted access to the functions of chimera.

_Diagram here_

***

## Backend

When executing the script task in the chimera engine, chimera will look up the `scripttaskjar` attribute fo find the jar file. Then it will
If the ScriptTask changes to the running state, the ...

***

## Architecture

_Here we can add a diagram of our architecture (with jar files)_

***

## Interfaces

```java
public interface IChimeraDelegate {

    void execute(IChimeraContext context);

}
```

***

## Sample Delegate

### IChimeraDelegate
```java
import bpt.chimera.scripttasklibrary.IChimeraContext;
import bpt.chimera.scripttasklibrary.IChimeraDelegate;

public class SimpleScriptTask implements IChimeraDelegate {

    @Override
    public void execute(IChimeraContext iChimeraContext) {
        // insert behavior code of script task here
    }

}
```

### IChimeraContext
```java
public interface IChimeraContext {

    void log(String message);
    void logError(String message);
    Object getAttribute(String dataObjectName, String attributeName);
    void setAttribute(String dataObjectName, String attributeName, String value);
    int getScenarioId();
    int getActivityId();
    int getFragmentId();

}
```

## Workflow

**Workflow will follow.**