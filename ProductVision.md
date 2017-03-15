## Vision Statment
The **Chimera Case Engine** aims to be an *academic process / case engine* that is
- useful for research & teaching
- easily extendible
- well-documented
- open source

## Main Features
* Integrated with the [Unicorn Event Platform](https://github.com/bptlab/Unicorn) such that Chimera can subscribe to event notifications and react to them, e.g. by starting new cases, aborting running tasks, decide event-based gateways
* RESTful API allows to decouple the UI (frontend) from the engine (backend)
* Webservice tasks: call a RESTful webservice from a task and store the results received as JSON into data objects
* Usage of process variables, e.g. for data-based gateways or in the URL of a webservice task

## Target Group
* Designers of Case Management Applications model and configure scenarios with Chimera
* Knowledge Workers use and adapt deployed scenarios
* Knowledge Workers can also design CM applications on their own
