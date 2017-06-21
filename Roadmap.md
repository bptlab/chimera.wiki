# Releases
The Chimera project loosely follows Roman Pichler's [GO product roadmap](http://www.romanpichler.com/blog/goal-oriented-agile-product-roadmap/).

## Currently working on

### Release 1.3 at ~end of April~
* **Goals**
  * easier development of Chimera by [refactoring the codebase](https://github.com/bptlab/chimera/wiki/Refactoring-Plan)
  * better usability
  * make execution of cases faster
* **Features**
  * slightly adapted UI 
  * use a persistence framework
  * clean, up-to-date documentation in one place
  * demo cases for main features
* **Metrics**
  * usability test of the new UI
  * database package removed

### Release 1.4

* Usecases for Chimera case engine derived from POIS exercises (which one can be solved using Chimera)
* "How to" description and small video clips are added
* Small demo models are available for features like events, gateways, service/user tasks, sensors as event source etc.
* One complex case model is described integrating all features, if possible
* Extension possibilities are discussed, but only one event/task should be implemented using BPMN extension behavior

## Next major version 2.0

* Test usability of Chimera, and understandability of fCM
* monitoring and visualization of the case state
* new UI
* support receiving (and sending) of messages / mails / RSS feeds, maybe implement in Unicorn and forward event?

## Mid-term goals
* Events change / update data objects (continuous event streams)
* simulation: load profiles, bottlenecks, testing of cases, ...
* generate an useful event log when executing cases (preliminary work exists), export, process mining?
* inter-model consistency: between OLC and fragment models (conformance + coverage), fragment models and domain models
* possible continuations from the current case state (preview of next steps)
* which activities will no longer be possible if I perform an activity => visualize, checking via data states
    * see model visualization story in backend
    * visualize waiting for events
* Support for binding: When multiple data objects are available that satisfy the data preconditions of an activity the user has to select a binding. The worklist could display multiple bindings: review paper (Peter's paper), review paper (Mary's paper), etc.
* Default values for case instantiation (or starting with event data)
* Multiple Data objects
    * modeling of list attributes
    * form generation for list attributes
    * expressions over list attributes

## Future (wild ideas)
* Deployment to a cloud environment, e.g. OpenStack, using Docker (Bosch)
        related to scalability concerns
* generalization into an event component and a case management component that offer services and are used in a larger context (Bosch)
* support for decisions and rules
* more BPMN events (parallel, multiple, ...)
* Business features: Create files, manipulate databases, integrate with other applications
* mobile app to enact cases

## Archive of last releases

### Release 1.2 on 17.03.2017
* **Goals**
  * provide stable starting point for Hiwis and Chimera AG
  * reduce technical debt
* **Features**
  * features developed in the BP are checked and work (again)
  * refactoring
* **Metrics**
    How can we measure if goals are reached? 
