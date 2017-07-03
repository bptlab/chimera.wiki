This wiki article will describe how the behavior of BPMN ScriptTasks can be implemented in a Model exported from [Gryphon](https://github.com/bptlab/gryphon).

***

## Instructions

**Instructions will follow.**

***

## Architecture

_Here we can add a diagram of our architecture (with jar files)_

***

## Sample Delegate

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

## Background Behavior

If the ScriptTask changes to the running state, the ...