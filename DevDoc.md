## Configuration

* [[How to configure Chimera| ChimeraConfig]]
* Database [[How to deal with schema updates|SchemaUpdate]]
* IDE configuration [[Configure intellij IDEA to deploy to tomcat| IdeaTomcat]]



## Event Integration
External events often influence and drive the execution of cases. Fragment models use BPMN events to express that an (external) event is expected (*catching* events) or produced by the case (*throwing* event). BPMN provides start, intermediate, boundary, and end events that can be of different types, e.g. message, signal, or timer events. The [Gryphon case modeler](https://github.com/bptlab/gryphon) uses catching message events to indicate that external events are expected. It allows to specify an *event query* in the [Esper](https://espertech.com/esper) processing language EPL as property of the model element that is registered with the event processing platform [Unicorn](https://bpt.hpi.uni-potsdam.de/UNICORN).

Further information on Event Integration can be found on a separate page [[Event-Integration]].

