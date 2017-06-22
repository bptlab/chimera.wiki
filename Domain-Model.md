## We need a Domain Model
I would like to have a class hierarchy with classes `CaseModel`, `DataModel`, `Fragment`, `DataClass`, that are instantiated when I receive a case model in JSON/XML format from [Gryphon](https://github.com/bptlab/gryphon). These classes should be aligned with the formal model of fCM. 
**To persist these classes they should either have JPA annotations or `save()` and `load(id)` methods.** As a developer I want to work with the OO representation and don't waste a single thought on the database representation. During execution I want to keep the case state in memory. Currently, each time I receive a REST call from the frontend, I load state via `DbObject` classes into the Instance classes, do some changes, write it into the database, and then throw the state away.  

## Status-quo
What is missing right now is a clear **Domain Model representing the concepts of fragment-based Case Management**. We have the hierarchy in `de.hpi.bpt.chimera.database` of classes with the prefix `Db` that provide really scary methods, the JAXB beans in `de.hpi.bpt.chimera.comparser.jaxb` used to de-serialize fragment XML and classes for the execution of cases, e.g. `ScenarioInstance`, `ActivityInstance`.

### database classes
From classes in the persistence layer I basically expect 2 methods: `save()` and `fromDatabase(id)` for getting objects into the database and out again. What the database classes, e.g. `DbControlNode` offer are methods like `getLabel(id)`, `getType(id)`, or `getFragmentId(id)`. This means I will call the database for every bit of information!

### jaxb beans
The JAXB beans are much better in this regard, they have a clean interface to the database. All provide a `save()` method to write the bean to the database. However, they just replicate the XML structure (which of course is their main purpose) and do not *link* the objects, e.g. a control node to its successor. Also they can not be loaded from the database.

### instance classes
The instance classes are used when a case model is instantiated. `ActivityInstance` represents an activity instance in the case, `BoundaryEvent` represents a boundary event, and so on. Here, formal model and class hierarchy are aligned well. However, the big problem is the linking of objects. An `ActivityInstance` does not know its successors, it has to ask the database (`DbControlFlow.getFollowingControlNodes(id)`). This is really bad, both for conceptual clarity and performance.

