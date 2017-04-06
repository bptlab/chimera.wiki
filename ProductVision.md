## Vision Statment
The **Chimera Case Engine** is an *process & case engine* that can execute case models. It is an research prototype that implements [fragments-based Case Management](http://bpt.hpi.uni-potsdam.de/Public/PCM).
It aims to be 
- useful for research & teaching (see our [[use cases|UseCases]])
- easily extendible, e.g. to add new activity and event types
- stable, well-documented open source software

## Main Features
* Integrated with the [Unicorn Event Platform](https://github.com/bptlab/Unicorn) such that Chimera can subscribe to event notifications and react to them, e.g. by starting new cases, aborting running tasks, decide event-based gateways
* RESTful API allows to decouple the UI (frontend) from the engine (backend)
* Webservice tasks: call a RESTful webservice from a task and store the results received as JSON into data objects
* Usage of process variables, e.g. for data-based gateways or in the URL of a webservice task

## Target Group
* Students and Teachers who want to learn about BPM or Case Management
* Researchers in the field of BPM or Case Management
