## Development Process

* [[How to work with branches and merge requests|BranchPolicy]]
* [[How to release a new version| ReleaseHowto]] 

## Configuration

* [[How to configure Chimera| ChimeraConfig]]

## Code Overview

The backend code is structured in the following packages

#### de.hpi.bpt.chimera.jcomparser 
Responsible for de-serializing case models sent from Gryphon case modeler and saving them into the database. Case models are specified using JSON, containing XML strings to represent fragments. For the exact specification of the input format, see the [Gryphon developer documentation](https://bpt.hpi.uni-potsdam.de/Gryphon/DeveloperDocumentation).

* The `jaxb` package contains XML wrapper classes for the deserialization of the fragments and their BPMN elements
* The `json` package contains JSON wrapper classes for the deserialization of the remaining scenario data.
* The `saving` package contains classes providing database access, to save newly deserialized fragments and scenario data.
* The `validation` package is used to perform different checks on a scenario. This includes:
    * Checking names to prevent SQL injection
    * Checking, that all data objects used in fragments belong to a data class defined in the case model
    * Checking the structural soundness of fragments
    * Validating that activities only perform such data object transitions that are conformant with the object lifecycle (OLC)

### de.hpi.bpt.chimera.jcore
This package handles the execution of cases.

* package `de.hpi.bpt.chimera.jcore.rest` defines the REST interface (created with [Jersey](https://jersey.java.net/)). The REST interface is documented with swagger. An interactive documentation is available at in the deployed system at https://bpt-lab.org/ChimeraDev/swagger.

* package `de.hpi.bpt.chimera.jcore.data` contains logic for managing data objects during the case execution. It creates and locks data objects and checks the termination condition.

* package `de.hpi.bpt.chimera.jcore.eventhandling` implements the integration with the event handling platform [Unicorn](https://github.com/bptlab/unicorn). See section Event Integration.

#### de.hpi.bpt.chimera.database 

#### de.hpi.bpt.chimera.history

#### de.hpi.bpt.chimera.util

#### de.hpi.bpt.chimera.janalytics

#### de.hpi.bpt.chimera.jconfiguration

## Event-Integration


## Database 

* [[How to deal with schema updates|SchemaUpdate]]

## IDE configuration

* [[Configure intellij IDEA to deploy to tomcat| IdeaTomcat]]