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
1. (*TODO*: Fragment preconditions are checked)
1. (*TODO*: Fragments with fulfilled preconditions are instantiated)
1. The `StartEvent` is instantiated and its control flow is enabled

## DataManager

The `DataManager` class is responsible for maintaining the `DataObject`s, their creation and locking/unlocking. `DataObject`s hold instances of `DataAttribute`s with an editable value.

