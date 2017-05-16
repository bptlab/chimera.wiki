## Vision Statment
The **Chimera Case Engine** is an *process & case engine* that can execute case models. It is a research prototype that implements [fragments-based Case Management](http://bpt.hpi.uni-potsdam.de/Public/PCM).
It aims to be 
- useful for research & teaching (see our [[use cases|UseCases]])
- easily extendible, e.g. to add new activity and event types
- stable, well-documented open source software

## Main Features
* Execution of case models
* Integrated with the [Unicorn Event Platform](https://github.com/bptlab/Unicorn) such that Chimera can subscribe to event notifications and react to them, e.g. by starting new cases, aborting running tasks, decide event-based gateways
* RESTful API allows to decouple the UI (frontend) from the engine (backend)
* Webservice tasks: call a RESTful webservice from a task and store the results received as JSON into data objects
* Usage of process variables, e.g. for data-based gateways or in the URL of a webservice task
* (Supports all the basic functionalities of a process engine and also case management)

## Target Group
* Students and Teachers
    * want to learn about BPM or Case Management
    * want to ask / solve exercises, e.g. for POIS lecture
* Researchers in the field of BPM or Case Management
    * want to quickly test out new approaches
    * want to evaluate their approaches

## Short-term goals
* Usecases for Chimera case engine derived from POIS exercises (which one can be solved using Chimera)
* "How to" description and small video clips are added
* Small demo models are available for features like events, gateways, service/user tasks, sensors as event source etc.
* One complex case model is described integrating all features, if possible
* Extension possibilities are discussed, but only one event/task should be implemented using BPMN extension behavior
