## Setting up the development enviroment

### Configuring your IDE

To ensure a uniform code style, developers have to observe certain style conventions. This is achieved easiest by importing the following Formatter.xml into your IDE.

## Development Process

### Working with branches
**Todo: harmonize this with github's pull requests**
* Main development branch is dev
* For larger issues feature branches should be created
* Rebase your feature branch often to avoid that it "drifts apart"
* Merge feature branches into dev with --no-ff option to git
* Write understandable commit messages (during interactive rebasing of your feature branch)

### Releasing a new Version

* Increase the version number in pom.xml
* Merge dev into master
* Tag the commit `git tag -a v1.X.Y -m "Release 1.X.Y"`

## How to write Tests

Here we describe how to create new tests for Chimera. The features that are currently tested (and the ones for which tests need to be written) are documented in [[TestedFeatures]].

Most features of Chimera are tested use case centered. This is especially true for all ControlNodes and ControlNodeInstances (for example there is a test for ExclusiveGatewayInstances). In simple terms, a CaseModel ist loaded, the Case is automatically executed and we check whether the result is correct.

 (by running code which executes some HumanActivities and so on). In the end the state of the Case is compared to the state which should be reached (this could be done by checking whether the right activities are i   

Therefore most tests load a CaseModel from a XML file. This file provides a CaseModel which was created for testing a specific component. For example a simple CaseModel for testing ExclusiveGatewayInstances could look like this:
<<TODO enter picture here>>
That CaseModel is then exported as XML file and saved in an appropriate folder under src/test/resources (for example src/test/resources/execution/ExlcusiveGatewayInstanceControlFlowTest.xml). For creating and saving CaseModels as XML file you can use [Gryphon](https://bpt-lab.org/gryphon). Now you can write your test. Therefore go to src/test/java, choose an appropriate package/folder and create a .java file containing the test. This means create a class with methods containing the test code and annotate these methods. We are using junit for testing. So for example you can annotate one method as `@Before`(to set up everything) and one as `@Test`(the actual test). These 2 methods are also the core of the most of the already existing tests. In the method annotated with `@Before` the CaseModel is load and parsed from the XML file and a CaseExecutioner ist generated to get a "running" Case of the CaseModel. Therefore you can use the function of the CaseModelTestHelper. (see the example code below).
`@Before`
	`public void setup() {`
		`cm = CaseModelTestHelper.parseCaseModel(filepath);`
		`caseExecutioner = new CaseExecutioner(cm, cm.getName());`
		`caseExecutioner.startCase();`
	`}`
The actual test code is in the method annotated with `@Test`. Often it's helpful to execute some Activities in here and afterwards check whether the Case is in the expected state. For executing the CaseExecutionTestHelper is a good idea. It provides functions for easily getting ActivityInstances and EventInstances by name which then can be executed (in our example you could get the HumanActivty with the name "activty1" and execute it). During the test you can use assertions to verify the State of the Case (in our example you could assert that at the beginning both activity1 and activity2 should be in state READY). See the sample code below for a better understanding.


Sample code:
`package de.hpi.bpt.chimera.execution.controlnodes.activity;`

`import static org.junit.Assert.assertEquals;`
`import static org.junit.Assert.assertTrue;`

`import java.util.ArrayList;`
`import java.util.Collection;`
`import java.util.HashMap;`
`import java.util.stream.Collectors;`

`import org.junit.Before;`
`import org.junit.Test;`

`import de.hpi.bpt.chimera.CaseExecutionerTestHelper;`
`import de.hpi.bpt.chimera.CaseModelTestHelper;`
`import de.hpi.bpt.chimera.execution.CaseExecutioner;`
`import de.hpi.bpt.chimera.execution.controlnodes.State;`
`import de.hpi.bpt.chimera.execution.data.DataObject;`
`import de.hpi.bpt.chimera.model.CaseModel;`
`import de.hpi.bpt.chimera.model.datamodel.DataClass;`
`import de.hpi.bpt.chimera.model.datamodel.ObjectLifecycleState;`

`public class SimpleExclusiveGatewayInstanceTest {`

	`CaseExecutioner caseExecutioner;`
	`String filepath = "src/test/resources/execution/SimpleExclusiveGatewayCaseModel.json";`

	`@Before`
	`public void setup() {`
		`CaseModel cm = CaseModelTestHelper.parseCaseModel(filepath);`
		`caseExecutioner = new CaseExecutioner(cm, cm.getName());`
	`}`

	`@Test`
	`public void ControlFlowTest() {`
		`// start the Case`
		`caseExecutioner.startCase();`
		`// get the both activities`
		`AbstractActivityInstance activity1 = CaseExecutionerTestHelper.getActivityInstanceByName(caseExecutioner, "activity1");`
		`AbstractActivityInstance activity2 = CaseExecutionerTestHelper.getActivityInstanceByName(caseExecutioner, "activity2");`
		`// at the beginning both activities after the ExclusiveGateway should be`
		`// in state READY`
		`assertTrue("Activity1 should be in State READY but isn't.", activity1.getState() == State.READY);`
		`assertTrue("Activity2 should be in State READY but isn't.", activity2.getState() == State.READY);`
		`// executing activity1`
		`caseExecutioner.beginDataControlNodeInstance(activity1, new ArrayList<DataObject>());`
		`// now because of the ExclusiveGateway activity2 should be skipped`
		`assertTrue("Activity2 shouldn't be in State READY anymore but still is.", activity2.getState() == State.SKIPPED);`
	`}`
`}`
