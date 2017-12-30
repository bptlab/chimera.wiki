# Refactoring Plan

## Step 1: Understand current state

- Create sequence diagram that shows the way case models are currently parsed and saved into the database
- Create a class diagram of classes in package `de.hpi.bpt.chimera.jcomparser`

## Step 2: Complete domain model

- Create class diagram of the planned domain model
- Starting with the classes in `de.hpi.bpt.chimera.jcomparser.[jaxb|saving|json]` add missing classes
- move classes of the domain model to new package `de.hpi.bpt.chimera.model`
- add parser classes for data model, fragment and case model in package `de.hpi.bpt.chimera.model.parser`
- during parsing create `CaseModel` object
- keep saving to database as it is for now!

## Step 3: Add JPA annotations

- Annotate the domain model classes
- Persist those classes into a separate database schema `chimeradbv2`
- Adapt the build process in Jenkins such that this schema is created

## Step 4: Understand runtime behavior

- Create sequence diagram that shows how case models are instantiated
- Create sequence diagram showing how a case can progress
- Create a class diagram of classes in package `de.hpi.bpt.chimera.jcore` (ExecutionService, ScenarioInstance, ControlNodeInstanc). No need to depict the detailed hierarchy, e.g. use AbstractExecutionBehavior in the diagram.

## Step 5: Use domain model classes during execution

- Where does the code use classes from the `de.hpi.bpt.chimera.database` package?
- Replace those uses with the new domain model classes (only for the modeling part, as there is no domain model for the runtime)
- Remove those database classes that are now obsolete

## Step 6: Domain model for case execution

- How to represent state at runtime?
- Create class diagram of domain model for the runtime
- Starting with the classes in `de.hpi.bpt.chimera.jcore.[controlnodes|data|executionbehaviors]` add missing classes
- Add JPA annotations to persist those runtime classes in schema `chimeradbv2`

## Step 7: Replace remaining database classes

- Use the runtime classes instead
- Finally, delete the database package

## Classes left to refactor

- execution.eventhandling.EventSpawner: Uses DbDataClass to find whether a DO is an event class
- parsing of event classes from Gryphon
- package janalytics deleted
- package jusermanagement deleted
- package database deleted
- jcomparser.validation.FragmentValidator: not re-implemented yet
- jcomparser.validation.SoundnessValidator: not re-implemented yet
- jcomparser.validation.* moved to validation.old, functionality commented out
- jconfiguration.rest.RestConfigurator: works for Email task configuration, package renamed to configuration
- **No runtime information is written to database, only the case model**
- jhistory.HistoryService needs access to DbLogEntry and DbScenarioInstance, needs to be re-implemented. Renamed package to history.
- util package needs to be checked
- jcore
  - need to implement BoundaryEvents
  - ReceiveTask should not be supported
  - IntermediateThrowEvent needs to be implemented
  - Get rid of event classes, they are data classes with a 'is_event' boolean flag, they are usual data classes, but can be used as input to intermediate throw events
- test
  - need to implement old tests