# Releases
The Chimera project loosely follows Roman Pichler's [GO product roadmap](http://www.romanpichler.com/blog/goal-oriented-agile-product-roadmap/).

## Currently working on

### Release 1.4 - timeframe: until April

**Goals**: 
* Demonstrate, test, and document features of Chimera
* Derive feature requirements from POIS and SMile
* Implement some new features

**Features**
* Usecases for Chimera case engine derived from POIS exercises and SMile usecases (which one can be solved using Chimera) with small demo models are available for features like events, gateways, service/user tasks, sensors as event source etc. One complex case model is described integrating all features, if possible.
* To improve the documentation a "How to" description and small video clips are added for each feature in the user guide
* Support for fragment pre-conditions (#31)
* Catching events can change existing data objects instead of always creating new ones (see #47)
* Extend test coverage, see https://github.com/bptlab/chimera/wiki/TestedFeatures#features-to-test-in-future

## Release 1.5 User Management

**Goals**
* Support basic user management functionality

The central notions of our user management sub-system are *user*, *organization*, *owner*, *member*, *(organizational) role*, and *system role*. Users can be members of an organization and hold several organizational roles. Users can create organizations, the creating user has the *(system role) owner*. An owner can define the organizational roles, add users to the organization (who then become members of that organization), and assign org. roles to members. Furthermore, users can have the *(system role) admin*, that allows to manage the Chimera system.

Case models belong to *organizations*, which can be viewed by members of the organization.
Conceptually, each organization will run its own Chimera instance. 

**Features**
* create new users and groups
* assign users to groups
* assign case models to users / groups
* users can log in and out
* users only see those case models that are assigned to them / their group
* rights
    - view case model
    - start case
    - view case
    - execute activities

**Open Questions**
* are user and groups modeled in Grypon or Chimera?
* if Chimera: is this configured similar to email tasks? 
* does Gryphon need to know about users and groups?
* what are the roles? Admin, ...
* who can start cases? What about cases triggered by external events?
* who can see cases?
* can users claim a case?


## Release 1.6 (new UI)

**Goals**
* Build a new, usable UI and/or a mobile app to enact cases

**Features**
* Requirements of case workers, *how would they want to work on their cases?*
* UI is responsive, works on mobile devices
* Connection to Unicorn is configurable via the UI (#33)
* Display more information about data objects, esp. attribute values (#27, #28, #30)

The main challenge of this release is to elicitate requirements and design the new UI accordingly. 

## Release 1.7 

**Goals**
* Integrate file uploads and script tasks developed in EdCM seminar
* Build new features that were identified relevant for SMile

**Features**
* File upload and access to uploaded files (implemented in EdCM branch)
* Script tasks (implemented in EdCM branch)
* Support concurrently running fragment instances (#32)
* Display more information about fragments (#35, #36)

## Chimera 2.0 - end of August

This should be released at the BPM conference in Sept. 2018
**Goal**
* Make Chimera known in the community
* Gather contributors
* Test usability of the Chimera approach

## Mid-term goals
* Which DO should be used to evaluate arc expressions, and to replace variables in email templates and JsonPath? This requires to introduce **bindings of DOs to fragment instances.**
* Create DOs during case instantiation, using default values or a form (case start triggers already allow to do this when cases are instantiated by external events)
* Events change / update data objects (continuous event streams)
* monitoring and visualization of the case state
* support receiving (and sending) of messages / mails / RSS feeds, maybe implement in Unicorn and forward event?
* simulation: load profiles, bottlenecks, testing of cases, ...
* generate an useful event log when executing cases (preliminary work exists), export, process mining?
* inter-model consistency: between OLC and fragment models (conformance + coverage), fragment models and domain models
* possible continuations from the current case state (preview of next steps)
* which activities will no longer be possible if I perform an activity => visualize, checking via data states
    * see model visualization story in backend
    * visualize waiting for events
* Support for binding: When multiple data objects are available that satisfy the data preconditions of an activity the user has to select a binding. The worklist could display multiple bindings: review paper (Peter's paper), review paper (Mary's paper), etc.
* Multiple Data objects
    * modeling of list attributes
    * form generation for list attributes
    * expressions over list attributes

## Future (wild ideas)
* Deployment to a cloud environment, e.g. OpenStack, using Docker (Bosch)
        related to scalability concerns
* generalization into an event component and a case management component that offer services and are used in a larger context (Bosch)
* manual tasks inside an activity. Can be executed in any order in a check list style. warn, when ending enclosing activity and open tasks remained
* support for decisions and rules
* more BPMN events (parallel, multiple, ...)
* Business features: Create files, manipulate databases, integrate with other applications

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

### Release 1.3 released in April 2018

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
