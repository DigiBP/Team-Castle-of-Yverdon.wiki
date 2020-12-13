# Add Medication Process: Service Integration

After successfully testing the Login Process the next step is to implement the "Add Medication" process. Within this part the client can enter the medication needed and it will be linked to the client in a database. The database we chose was to built a Google Sheet to store the information.

![addmedprocess](https://user-images.githubusercontent.com/62790943/102010682-ed653900-3d3f-11eb-8c72-c2b8f9ca9485.png)

**Content**:
* [Step 1: Camunda Modeler](https://github.com/DigiBP/Team-Castle-of-Yverdon/wiki/Add-Medication-Process/_edit#step-1-camunda-modeler)
* [Step 2: Create API in Integromat](https://github.com/DigiBP/Team-Castle-of-Yverdon/wiki/Add-Medication-Process/_edit#step-2-create-api-in-integromat)
* [Step 3: Test Scenario on Postman](https://github.com/DigiBP/Team-Castle-of-Yverdon/wiki/Add-Medication-Process/_edit#step-3-test-scenario-on-postman)
* [Step 4: Integrate API in Camunda Modeler](https://github.com/DigiBP/Team-Castle-of-Yverdon/wiki/Add-Medication-Process/_edit#step-4-integrate-api-in-camunda-modeler)
* [Resources Add Medication Process](https://github.com/DigiBP/Team-Castle-of-Yverdon/wiki/Add-Medication-Process/_edit#resources-add-medication-process)


## Step 1: Camunda Modeler
To start the process we have to add a new user task which is displayed below which is called "Type name of medication". In this step the user enters the requested medication. Therefore a form with the ID "name" was set up in Camunda. To complete this part of the process another Service task was inserted in the bpmn model. The setup of this task will be explained in step 4.

<img src="https://user-images.githubusercontent.com/62790943/102010998-e3443a00-3d41-11eb-83a3-bdfaa85c0182.png" width="600" />

## Step 2: Create API in Integromat 
To start off the Service Integration we set up a new scenario in Integromat. To start the scenario off the Custom webhook tool was used with a new webhook "mymedication". 

<img src="https://user-images.githubusercontent.com/62790943/102011081-4cc44880-3d42-11eb-92b1-735835569dc8.png" width="500" />

The second tool used is "Set variable". The Tool generates a random number with no decimal places and is then saved as the variable "key". So with each newly added medication a unique key is generated and linked together. 

<img src="https://user-images.githubusercontent.com/62790943/102011832-20f79180-3d47-11eb-826d-02e5e7f4bf62.png" width="500" />

The next tool we used is the Google Sheets "Add a row", which was connected to the sheet "Profile" in the spreadsheet "MedicineList". The sheet is used to connect the newly added medicine to the variable "key" which was created in the tool before.

<img src="https://user-images.githubusercontent.com/62790943/102012104-bd6e6380-3d48-11eb-83ea-2ba2e474d49b.png" width="500" />

Continuing the scenario a Google Sheet "Update a Cell" was used. The tool is connected to e new sheet called "Key". This sheet is used to update the key variable after every new entry of medicine. 

<img src="https://user-images.githubusercontent.com/62790943/102012202-4c7b7b80-3d49-11eb-96fc-d855b4570498.png" width="500" />

To finish the scenario the tool "Webhook response" is used in Integromat. The response should then show the newly added medication by the user. 

<img src="https://user-images.githubusercontent.com/62790943/102012284-cc094a80-3d49-11eb-8622-befb7ab9c334.png" width="500" />

### Step 3: Test Scenario on Postman
To test the url and see if the process works we used Postman. The url from the first Webhook was copied and then pasted in the Postman in a POST request. In the tab "Header" the standard Key "Content-Type" with the value "application/json" was added.

<img src="https://user-images.githubusercontent.com/62790943/102012395-4934bf80-3d4a-11eb-8231-dd6ebec14e62.png" width="1000" />

In the tab "Body" the relevant code was implemented to see if the variables are connected. When sending the request we received the following output and could start implementing the process into Camunda.

In the tab "Body" the the code below was entered. This concludes the implementation in Postman and only leaves the task to send the request. 

``{"drugs":"Ibuprofen"}``

After the request was sent we received the following message which shows that the request worked.

** Show postman screenshot result add medication**

### Step 4: Integrate API in Camunda Modeler
Now that the Service Integration is set up this can be implemented in the Camunda Modeler. The following properties were added in the Service Task "Ad medication to profile". There we used the Implementation "Connector". The following Input Parameters were added to connect Camunda to Integromat.

* method
<img src="https://user-images.githubusercontent.com/62790943/102012531-4c7c7b00-3d4b-11eb-8e43-17c6f78db3ae.png" width="250" />

* headers
<img src="https://user-images.githubusercontent.com/62790943/102012538-5e5e1e00-3d4b-11eb-845e-fe01c9f31f28.png" width="250" />

* url 
<img src="https://user-images.githubusercontent.com/62790943/102012547-6918b300-3d4b-11eb-8a41-634458b6c03c.png" width="250" />

* payload. For the Script the following Code was used: ``out = JSON.stringify({"name":name});``
<img src="https://user-images.githubusercontent.com/62790943/102012554-73d34800-3d4b-11eb-8954-a30bc8dd802a.png" width="250" />

The whole process was then deployed to the Herokuapp and tested and works as planned. From this we went on the digitalize the process further.

### Resources Add Medication Process









