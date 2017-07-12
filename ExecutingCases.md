This wiki page describes how cases are instantiated and executed by the Chimera case engine.

## Execution Service
(**Todo: split up in ExecutionService and CaseExecutioner**)
The `ExecutionService` class handles the creation and execution of cases. For each case model a new `ExecutionService` object is created, responsible to handle that case model and its cases. A static map relates case model ids to the respective `ExecutionService` object. 

### ~ScenarioInstance~ Case
The `Case` class (**Todo: not yet renamed**) represent a running case. Cases have `FragmentInstance`s, and `ControlNodeInstance`s. Their data objects are managed by a `DataManager`.

### Control Nodes and Control Node Instances
Different sub-types of `ControlNodeInstance`s, e.g. `ActivityInstance`, `GatewayInstance`, or `EventInstance`. 
**Todo: find a better name for 'control node'**

The behavior of control nodes is determined by its incoming, outgoing and execution behavior. **Todo: merge this directly into the node**.

### Case Instantiation

Case are instantiated either via the Frontend (by clicking on the "Start Case" button on the Case Model overview page) or by a case start trigger (when an external event is received). When a case is instantiated the following steps happen:

1. A new case object is created (maybe by a `CaseFactory`?)
1. Initial data objects are created when the case is started via a case start trigger
1. Fragment preconditions are checked
1. Fragments with fulfilled preconditions are instantiated
1. Model elements (tasks, gateways, events) are instantiated

## DataManager

`DataObjectInstance`s and `DataObjectAttributeInstance`s

