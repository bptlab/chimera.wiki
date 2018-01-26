* ## parser
  * **CaseModelManagerTest** (Tests the CaseModelManagers ability to parse, save and load different versions of a CaseModel)
  * **CaseModelParserTest** (Tests the parsing of the DataModel part of a CaseModel. Therefore tests whether DataClasses, EventClasses, DataAttributes and the ObjectLifecycle are parsed correctly.)
  * **CaseModelSavingTest** (Also tests saving of a CaseModel.)
  * **DataFlowParserTest** (Tests right parsing of pre- and Postconditions.)
  * **BpmnXmlFragmentParserTest** ( Very simple test for parsing of incoming and outgoing ControlNodes. Maybe should be extended.)
  * **EventParserTest** (Tests the correct parsing of the event behavior for message- send and receive, timer-, and timer-/message- boundary events.)

* ## CasePersistence
  * SimpleCasePersistenceTest (Test the persistence of running cases. Therefore do the same as ExclusiveGatewayInstanceControlFlowTest but now only execute half of the case, save everything to the database (via PersistenceManager), load the half executed case again and execute the rest of the case.)

* ## execution
  * ### controlnodes
    * #### activity
      * **EmailActivityInstanceTest** (Tests the correct controlflow of an EmailActivtiy (automatic termination) but does not check the correct creation and sending of Emails.)
ExclusiveGatewayInstanceControlFlowDecisionsTest (Test the evaluation of transition conditions like [(3>5 | 2>=3 | 10<=9 | 10<10) & 1=1 ] and the correct activation of corresponding activities after an ExclusiveGateway)
      * **ExclusiveGatewayInstanceControlFlowTest** (Checks whether the controlflow of an ExclusiveGateway works correct and that the correct corresponding activities are activated, and skipped)
      * **SimpleBeginHumanTaskTest** (Tests the behavior of an HumanTask when it becomes controlflow enabled including testing of a to the activity connected Dataclass.)
      * **SimpleTerminateHumanTaksTest** (Equivalent to SimpleBeginHumanTaskTest but now the termination is checked.)
      * **WebServiceTaskInstanceTest** ( Tests a CaseModel with one simple WebServiceTask whose result is saved to an DataAttribute. Attention: This test relies on the web-api of https://www.reisewarnung.net/api?country=DE\.)
    * ### event
      * #### behavior
        * **MessageReceiveBehaviorTest** (Tests the correct controlflow and registratation of MessageReceiveEvents. Therefore only the registration at the EventDispatcher is checked and not the interaction with unicorn.) 

# Features To Test In Future






