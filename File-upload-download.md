This wiki page describes how the user can upload or download files using Chimera case engine.

### Description

`DataObject` includes the hashmap of `DataAttributeInstance` s. If the data object has an attribute of file type, you can eventually upload or download it according to the process model. 

###  Frontend
 
In frontend the object with file data attribute type and without it are handled differently. For file objects there will be created extra entry in the database and shown additional buttons in UI.
 
To upload or download the file you have to model an activity where this object is used as output/input. For example, you run the process and begin the activity where the file object is created. If you click terminate, you see the form to fill the attributes. If the object has a file, you see the upload and download button direct by attribute name. 
 
The upload/download are implemented via REST.
 
### REST

The whole implementation you can find in `ActivityRestService`. 
By upload the engine executes POST query, what has following path
`"files/{attributeID}/"`
The upload function is invoked in `scenarioInstanceController` from where it is sent to `ActivityRestServer`, that handles the uploaded file.
 
By download the engine executes GET query with following path
`"/files/{attributeID}/filename"`
 
`DataObject` can include just one distinct File object. Currently the user can't overwrite the existing file owned by data object. Once you upload the file, you can't change it. 
 
### Database

Files are saved in the Database in the Table `fileUploads`. This decision was made to simplify the explicit correlation between `dataattribute_id` in `DataAttributeInstance` and `attribute_id` in `fileUploads`. The schemata for table has the following structure 

fileUploads
 
* attribute_id (int(11))
* file (LONGBLOB)
* filename (varchar(255))

### Upload/download workflow 

To test the feature you can use the fragment modeled in Gryphon Modeler that demonstrates the data handling in Chimera. The model is packed in jar file you can find [here](https://github.com/bptlab/chimera/blob/EdCM-FileObject/docu/use%20cases/MA%20Seminar/gryphon%20modeler/MASeminar(fragments%2011-14).json).
 
1. Export to Chimera the process model that includes data objects with File attribute(-s). You can use Gryphon Modeler as well as Postman to send the data to Chimera.
2. Start the new instance of case.
3. Run the process till you come to the activity where data handling happens.
4. When you click on terminate activity, you see the opened form where you can upload the file. 
5. Immediately after uploading you can download the file.
6. The file after upload is saved to the database.

### Modelled case 
![Paper Handling Process](https://github.com/bptlab/chimera/blob/EdCM-FileObject/docu/use%20cases/MA%20Seminar/signavio/Fragment%2011-14.%20Paper%20Handling%20Process.png)

### Use Case: Master Seminar Planning

The documented feature was implemented within the scope of modeling and implementing the following use case. 

Every semester the BPT Chair offers master seminars for students. The planning and execution of seminar consists of the various processes synchronized with each other. In order to simplify and automate the whole process group of students collaborating with the experts in the field created and executed business process using Gryphon Modeler and Chimera Engine.

Here you can find the results of the work:
json file of models implemented and Gryphon, that can be deployed in Chimera engine directly - [click here to json file](https://github.com/bptlab/chimera/blob/EdCM-FileObject/docu/use%20cases/MA%20Seminar/gryphon%20modeler/MASeminar.json)

archive with models from Signavio Modelling Tool - [click here to archive](https://github.com/bptlab/chimera/blob/EdCM-FileObject/docu/use%20cases/MA%20Seminar/signavio/MA%20Seminar%20Signavio.sgx)