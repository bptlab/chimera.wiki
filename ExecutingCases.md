This wiki page describes how cases are instantiated and executed by the Chimera case engine.

![](img/chimera_execution.png)

## Execution Service
The `ExecutionService` class handles the creation and managing of case executioner. For each case a new `Case Executioner` object is created. A map relates ids of case model to the existing `Case Executioner` objects. 

### Case Executioner
The 'CaseExecutioner' class handles the execution of a case 

### Case
The `Case` class represent a running case. Cases have `FragmentInstance`s, and those have `AbstractControlNodeInstance`s. The data objects of the case are managed by a `DataManager`.

### Control Nodes and Control Node Instances
Different sub-types of `AbstractControlNodeInstance`s, first `AbstractDataControlNodeInstance`s with sub-types `ActivityInstance`, and `EventInstance` and second `GatewayInstance`.

The behavior of control nodes is determined by its class (`enableControlFlow`, `begin`, `terminate`, `skip`).
`Event`s may have a `SpecialEventDefinition` and therefore the `EventInstance` can have special `EventBehavior`, e.g. `MessageSendEventBehavior`, `MessageReceiveEventBehavior`, `TimerEventBehavior`.

### Case Instantiation

Case are instantiated either via the Frontend (by clicking on the "Start Case" button on the Case Model overview page) or by a case start trigger (when an external event is received). When a case is instantiated the following steps happen:

1. A new case object and its appropriate case executioner is created
1. Initial data objects are created when the case is started via a case start trigger
1. Fragment instances for each fragment are created in state `init`
1. Instances for activities and events are created in state `init`
1. Data pre-conditions of each fragment instance are checked (case start trigger can produce DOs)
1. If fragment pre-conditions is fulfilled the state of the fragment instance is changed to `enabled`
1. The `StartEvent` is instantiated and its control flow is enabled
1. check the first control node after start event for fragment instances in state `enabled`
    1. activity instance
        - check data pre-conditions (input set)
        - if fulfilled: change state of activity instance to `enabled`
        - `enabled` activity instances are displayed in frontend, can be started by user. **Automatic tasks do not begin automatically, if they are the first control node!** 
    1. event instance
        - message receive event: register event query (**is there a state for event instances?**)
    1. gateway instance: enable following control nodes according to type of gateway 

## DataManager

The `DataManager` class is responsible for maintaining the `DataObject`s, their creation and locking/unlocking. `DataObject`s hold instances of `DataAttribute`s with an editable value.

