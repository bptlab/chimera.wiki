# Releases
The Chimera project loosely follows Roman Pichler's [GO product roadmap](http://www.romanpichler.com/blog/goal-oriented-agile-product-roadmap/).

## Currently working on

### Release 1.3 at end of April
* **Goals**
  * have a more usable UI to ease the task for the BA seminar working with Chimera
  * make Chimera faster by using a persistence framework
* **Features**
  * the new PlanUI!
  * use a persistence framework
  * clean, up-to-date documentation in one place
* **Metrics**
  * usability test of the new UI
  * database package removed

## Future (wild ideas)
* Deployment to a cloud environment, e.g. OpenStack, using Docker (Bosch)
        related to scalability concerns
* generalization into an event component and a case management component that offer services and are used in a larger context (Bosch)
* support for decisions and rules
* more BPMN events (parallel, multiple, ...)
* Business features: Create files, manipulate databases, integrate with other applications
* mobile app to enact cases

## Mid-term goals
* Events change / update data objects (continuous event streams)
* support receiving (and sending) of messages / mails / RSS feeds, maybe implement in Unicorn and forward event?
* simulation: load profiles, bottlenecks, testing of cases, ...
* generate an useful event log when executing cases (preliminary work exists), export, process mining?
* inter-model consistency: between OLC and fragment models (conformance + coverage), fragment models and domain models
* possible continuations from the current case state (preview of next steps)
* which activities will no longer be possible if I perform an activity => visualize, checking via data states
        see model visualization story in backend
        visualize waiting for events
* Support for binding
    When multiple data objects are available that satisfy the data preconditions of an activity the user has to select a binding
    The worklist could display multiple bindings: review paper (Peter's paper), review paper (Mary's paper), etc.
* Default values for case instantiation (or starting with event data)
* Multiple Data objects
        activities can create new data objects
        bindings: select DO an activity works on
        modeling of list attributes
        form generation for list attributes
        expressions over list attributes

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
