### Backend

The project is structured into eight modules.

-   [jcomparser](#jcomparser): Deserialization logic
-   [jcore](#jcore): Execution logic
    -   [jcore](#controlnodes/executionbehaviors/flowbehaviors)
    -   [eventhandling](#eventhandling)
    -   [rest](#jcore/rest)
    -   [data access layer](#jcore/data)
-   [database](#database): Data Access Layer
-   [history](#jhistory): History of the case models
-   [util](#util) : helper methods
-   [janalytics](#janalytics) : Analysis of case models
-   [settings](#settings): Should be merged to utils
-   [jconfiguration](#jconfiguration): configuration of email and
    webservice tasks

#### Overview:

<img src="https://github.com/bptlab/chimera/blob/gh-pages/img/chimera%20_backend_overview.png" alt="architecture" width="60%">

For REST documentation see:
[Swagger](https://bpt-lab.org/ChimeraDev/swagger/)

#### jcomparser

This package contains the logic to deserialize case models and save them
to the database. Case models are specified using JSON, containing XML
strings to represent fragments.\
For the exact specification of the input format, see the Gryphon
developer documentation.\
It is divided into four subpackages.

-   The `jaxb` package contains XML wrapper classes for the
    deserialization of the fragments and their BPMN elements.
-   The `json` package contains JSON wrapper classes for the
    deserialization of the\
    remaining scenario data.
-   The `saving` package contains classes providing database access, to
    save newly deserialized fragments and scenario data.
-   The `validation` package is used to perform different checks on a
    scenario. This includes:\
    -   Checking names to prevent SQL injection
    -   Checking, that all dataobjects used in fragments belong to a
        dataclass defined in the scenario
    -   Checking the structural soundness of fragments
    -   Validating the OLC conformance of the data object transitions
        from the fragments against

After the deserialization the jcomparser saves the model into control
flow logic and the data model of the scenario. The control flow model is
shown in this figure: 
- controlflow model:
<!-- [[https://github.com/bptlab/chimera/blob/gh-pages/img/chimera%20_backend_overview.png|alt=control flow]] -->
<img src="https://github.com/bptlab/chimera/blob/gh-pages/img/controlflow_model_new.png" alt="control flow model" width="50%">
Nodes represent tables in database.

The container for the control flow model are fragments. The original xml
for the fragment is stored in the `fragmentxml` table. This can be used
display the fragments. As one can see the central class of a
fragment is the `controlnode`. Controlnodes are connected to each other
via the `controlflow` table. If the control node is an activity and
can have a boundary event,it is saved in the `boundaryeventref` table.
%BR% Automatically executed control nodes need additional information.
This information is stored in the `event` or `timerevent` table. Any
other special tasks (e.g. WebServiceTasks) are saved as tasks with
special types in the ` controlnode ` table. If the control node can
automatically write data, it also has pathmappings associated with it
defining how to set the data appropriately.
* data model:
<img src="https://github.com/bptlab/chimera/blob/gh-pages/img/datamodel_new.png" alt="control flow model" width="60%">


Nodes represent tables in database.

The central elements of the data model are the ` dataclass `, `state`,
`dataattribute` and the `datanode` table. Data nodes are the
representation of data objects in the various fragments. Each data
object has a data class associated with it. This class can define a list
of data attributes and states, which it can be in. Those states can be
defined via an object life cycle or extracted from the fragments. %BR%
The data model is relevant for three aspects:

1.  Data preconditions or output
2.  Termination of a case
3.  Initialization of a case

Data preconditions and output are stored in the `dataset` table. Each of
those data sets consists of one or multiple data nodes defining the
state and data class of the required input data or the data that should
be written. %BR% Termination conditions define a set of dataclasses and
respective states that allow the termination of a case by the user.

#### jcore

The jcore module contains the logic for the execution of case models and
the java representation of the BPMN model. Each started case model is
represented by a ` ScenarioInstance ` class, which encapsulates the
control and data flow of a case model. The control flow is represented
by the ` FragmentInstance` objects. The ` ExecutionService ` provides
methods to access the scenario instances from the REST interface. The
other parts of the logic are contained in five submodules.

-   controlnodes
-   data
-   eventhandling
-   executionbehaviors
-   flowbehaviors
-   rest

##### controlnodes/executionbehaviors/flowbehaviors {#controlnodes/executionbehaviors/flowbehaviors}

<img src="https://github.com/bptlab/chimera/blob/gh-pages/img/jcore_structure.png" alt="structure of the core" width="60%">

The central building block of the control flow are control nodes. They
contain events, activies and states. Every control node supports the
transitions *begin*, *controlflowenable*, *terminate* and *skip*.
Subclasses can also support additional transitions. The result of those
transitions is specified by the behaviors of the control node. Each
control node can have a incoming and outgoing behavior that are
triggered at the start and end of a control node. Moreover each control
node can have an execution behavior, which is used when the control node
is running."}

##### eventhandling

The `eventhandling` submodule contains logic to integrate events from a
external source into the execution. Events can either be used to **start
new cases** or are **embedded in the controlflow** . All external events
are collected using a
[Unicorn](https://bpt.hpi.uni-potsdam.de/UNICORN/WebHome) instance. This
allows to specify event queries in the
[Esper](http://www.espertech.com/esper/) query language. Every
event has have a specific type, defining the possible values. Those
event types have to be modeled along the rest of the data model. Event
types and start queries are registered after a new model has been send
to the jcomparser. The other events are registered as soon as the
*begin* transition was triggered. 

* event registration:\
<img src="https://github.com/bptlab/chimera/blob/gh-pages/img/sequence.png" alt="control flow model" width="60%">
The subscription mechanism is performed by the `eventdispatcher` class.
When registering an event in Unicorn, a callback path
`/api/eventdispatcher/scenario/&lt;scenarioId&gt;/instance/<scenarioInstanceId>/events/<eventId>`
is send with the request, on which Chimera will be notified if the
respective event is triggered. For further reference see [Extending a
Case Management Execution Engine to integrate Event
Processing](https://bpt.hpi.uni-potsdam.de/foswiki/pub/Chimera/CMPublications/Bachelorarbeit_Jonas.pdf)

##### rest {#jcore/rest}

The REST interface is created using [Jersey](https://jersey.java.net/).
For the complete specification please refer to the Swagger documentation.
Before a request is handled by the REST interface, it is filtered by the
`AuthorizationRequestFilter` to check whether the passed ids are
correct.

##### data {#jcore/data}

The data submodule contains logic for the creation and modification of
data objects during the course of a case and the termination. The
central class managing the data for a scenario is the `DataManager`.
%BR%

#### database

The `database` module contains the access layer to the database. All
data access objects inherit from the `DbObject`, which provides methods
for executing SQL queries via and also provides a mapping between
relational data and Java data structures/types. %BR% The
`ConnectionWrapper` class provides the connection to the MySQL database.
It is also responsible for reloading the schema if there is a new
version available. The version can be configured in the pom.xml.

#### jhistory {#history}

Provides classes and a REST interface for logging and retrieving the
steps of the case execution. The things that are logged by Chimera are:

1.  Change of state in activity instances
2.  Change of state of events
3.  Change of state of data objects
4.  Change of value of a data attribute

Those changes can be requested at
`history/v2/scenario/{scenarioId}/instance/{scenarioInstanceId}`. The
result will be a json array of entries with the format.

``` {.prettyprint}
{
    "loggedId": {id},
    "label": "{label}",
    "oldValue": "{oldValue}",
    "newValue": "{newValue}",
    "timeStamp": {Date},
    "cause": {causeId}
}
```

Where `loggedId` is the Id of the (activity | data object | data
attribute | event).The time stamp is in the format: “YYYY-MM-DD
HH:MM:SS.SSS” The `cause` field is used to indicate whether the
transition is a result of another transition.

##### XES support

To support analysis of case models via the well known [PROM
tool](http://www.promtools.org/doku.php) there is the possibility to
export the history of all instances of a case model in the [XES data
format](http://www.xes-standard.org/).\
This can be achieved via the a GET request to
`history/v2/scenario/{scenarioId}/export`\
The format is as follows:

``` {.prettyprint}
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<log xmlns="http://www.xes-standard.org">
    <trace>
        <event>
            <timestamp key="timestamp" value="YYYY-MM-DD HH:MM:SS.SSS"/>
            <string key="entryId" value="entryId"/>
            <string key="type" value="ACTIVITY"/>
            <string key="value" value="{newValue}"/>
            <string key="label" value="{label}"/>
            <string key="id" value="{valueId}"/>
            <string key="cause" value="{causeId}"/>
        </event>
        ...
    </trace>
    ...
</log>
```

Where each trace represents one specific instance of a case model. The
type is analogous to the types in the Chimera log format (activity |
data object | data attribute | event).\
The big difference in comparison to the Chimera Log format is that XES
represents only the new state, not a state transition. Therefore, only
the “value” key is present, which is equivalent to the new value.\
entryId is the id of the log entry itself.

#### janalytics

Provides algorithms and methods to analyze the case execution, as well
as a REST interface for calling these methods. The package builds on an
extensible architecture, based on the `AnalyticsService` interface. For
further reference see [Jans bachelor thesis]{}.

#### jconfiguration {#jconfigurator}

This package provides a REST interface for configuring E-Mail-Task and
Webservice-Task behavior for cases. It also provides a method to
terminate/delete whole scenarios. settings

Contains the \`PropertyLoader\`, that is used to read and cache the
properties from the \`config.properties\` file. It provides methods for
accessing and setting a property by name.

#### util

Different utility methods for converting data structures to JSON/XML,
and for operations needed for computing input and output sets in
fragments.

#### resources

This folder contains configuration files and database schema files.\
- `config_template.properties` should be copied to `config.properties`,
where the individual properties for database access, unicorn connection
are defined. Also defines specific parameters like self-deploypath and
database schema file, which are needed for distinguishing between a
local development environment and Jenkins.\
- `log4j.properties` contains the logging properties, i.e. to what file
the logs should be written, and what and how log entries are displayed.\
- `JEngineV2_schema.sql` and `JEngineV2_schema_jenkins.sql` contain the
database schema, which is loaded into the database when starting the
webapp in Tomcat, if there is a new database schema version given in the
`pom.xml`. The Jenkins version contains a placeholder for the database
schema name, which will be filled in by Jenkins according to the name of
the build job. The local version just has the default name, which makes
it easier to reload the database schema in case it was deleted or has
crashed in the course of development/testing.

### JFrontend

#### Task:

The task of the JFrontend is to visualize the result of the execution
engine and allow the user to easily control and manage its modules and
packages.

#### Realization:

The JFrontend implements a MVC pattern based on
[AngularJS](http://www.w3schools.com/angular/default.asp).

webapp

app

images

scripts

-   controllers
-   directives
-   app.js

styles

views

-   directives

index.html

#### Main app.js file

The App.js file includes all external modules for angular. Additionally
the routing for the AngularJS App is defined in this file (Condition
-&gt; Template, Controller, ControllerAlias).

#### index.html file

In the index.html file the stylesheets, controllers and the directives
are imported. In the body the ScenarioInstanceController is loaded by
default and the sidebar is defined.

#### Layout structure

Each “state” has its own content layout that can be modified in the
appropriate HTMl file in the views folder. The basic layout is created
with just a few main elements in the index.html, as described above:

1.  header top header
2.  aside menu left sidebar navigation
3.  ui-view main container for page elements

#### Directives

AngularJS lets you extend HTML with new attributes called Directives.
AngularJS has a set of built-in directives which offers functionality to
your applications. AngularJS directives are extended HTML attributes
with the prefix ng-.\
[More
Information](http://www.w3schools.com/angular/angular_directives.asp)

#### Asynchronous Fetching within AngularJS

AngularJS is fetching its own data asynchronously to improve the user
experience. Therefore, when navigating to a new page in the Chimera
frontend, the first request from AngularJS is meant to fetch its own
body content. The following sequence diagram is representing this flow.\
![](https://programmaticponderings.files.wordpress.com/2015/01/custom-search-architecture-angular2.png)\
[Image
source](https://programmaticponderings.files.wordpress.com/2015/01/custom-search-architecture-angular2.png)\
Routing is defined in the app.js file. There are the allocations between
views and controllers. The views have their appropriate files in the
view folder. Controller have their files stored in scripts/controllers.
The service factory is implicitly included in the controller files. The
API is located in the Chimera backend which is contacted by the
controller. Editable xmls for models (created with draw.io):\
[Controlflow Model](https://github.com/bptlab/chimera/blob/gh-pages/files/controlflow_model.xml)\
[Data Model](https://github.com/bptlab/chimera/blob/gh-pages/files/data_model.xml)\