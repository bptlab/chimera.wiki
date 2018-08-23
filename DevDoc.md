# Developer Documentation
This page is the starting point to find information about the architecture, components, concepts, and implementation of the Chimera case engine.

## Architecture
- The [**architecture**](Architecture) page presents the architecture of the Chimera case engine and briefly goes over all components.

## RESTful API
- The [**Chimera API**](Chimera-API-v3) page gives an overview of the RESTful API.

## Persistence Layer
- The [**Chimera persistence layer**](Persistence-Layer) page describes how the case models and cases are persisted in the database using the Java Persistence API with [EclipseLink](https://www.eclipse.org/eclipselink).

## Frontend / Chimera UI
- The [**Chimera UI**](Chimera-UI) page describes the user interface of Chimera. *This is currently a work in progress, as we plan to re-implement the UI in [milestone 1.6](Roadmap#release-16-new-ui)*.

## Executing Cases
- The [**case execution**](ExecutingCases) page explains the semantics of Chimera, i.e. how activities are executed, how data objects are created and updated, and overall how cases are executed.

## Event Integration
External events often influence and drive the execution of cases. Fragment models use BPMN events to express that an (external) event is expected (*catching* events) or produced by the case (*throwing* event). BPMN provides start, intermediate, boundary, and end events that can be of different types, e.g. message, signal, or timer events. The [Gryphon case modeler](https://github.com/bptlab/gryphon) uses catching message events to indicate that external events are expected. It allows to specify an *event query* in the [Esper](https://espertech.com/esper) processing language EPL as property of the model element that is registered with the event processing platform [Unicorn](https://bpt.hpi.uni-potsdam.de/UNICORN).

Further information on Event Integration can be found on a separate page [[Event-Integration]].
- The [**event integration**](Event-Integration) page explains how external events can trigger and advance cases using the [Unicorn event processing platform](https://github.com/bptlab/unicorn).

## Build, Deployment & Configuration
This section explains the process of building the source code, configuring it, and deploying it to our servers.
The process is automatically triggered each time a commit is pushed into the `dev` or `master` branch. It involves the CI tool [Jenkins](https://jenkins-ci.org), [dockerhub](https://hub.docker.com), and software running on our servers.

The details are explained on the [build & deployment page](Build-and-deployment-process).

The configuration process necessary to run different instances of Chimera on one server is explained in detail on the [Chimera configuration page](ChimeraConfig). You can use a similar setup to run Chimera in your organization.


