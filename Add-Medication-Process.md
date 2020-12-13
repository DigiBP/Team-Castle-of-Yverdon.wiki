# Add Medication Process: Service Integration

After successfully testing the Login Process the next step is to implement the "Add Medication" process. Within this part the client can enter the medication needed and it will be linked to the client in a database. The database we chose was to built a Google Sheet to store the information.

**Content**:
* [Step 1: Camunda Modeler](https://github.com/DigiBP/Team-Castle-of-Yverdon/wiki/Add-Medication-Process/_edit#step-1-camunda-modeler)
* [Step 2: Create API in Integromat](https://github.com/DigiBP/Team-Castle-of-Yverdon/wiki/Add-Medication-Process/_edit#step-2-create-api-in-integromat)
* [Step 3: Test Scenario on Postman](https://github.com/DigiBP/Team-Castle-of-Yverdon/wiki/Add-Medication-Process/_edit#step-3-test-scenario-on-postman)
* [Step 4: Integrate API in Camunda Modeler](https://github.com/DigiBP/Team-Castle-of-Yverdon/wiki/Add-Medication-Process/_edit#step-4-integrate-api-in-camunda-modeler)
* [Resources Add Medication Process](https://github.com/DigiBP/Team-Castle-of-Yverdon/wiki/Add-Medication-Process/_edit#resources-add-medication-process)


## Step 1: Camunda Modeler
The process which



After finishing the last segment where the Login Process was implemented the new Service Integration regarding the Medication List is added. After this implementation the Google Sheet should also contain _a list of medication for the client._

![FullModel Camunda](https://user-images.githubusercontent.com/62790943/101618445-48caba80-3a12-11eb-9716-25a0417cfd5f.png)

Within the user task "Type name of medication" a new form field was added where the customer can insert the requested medication. 

## Step 2: Create API in Integromat 

Again we started by using the "Custom webhook" tool where a new webhook name was added.

**Show picture of webhook properties**

When we first implemented the process the second tool "Set variable" was not used but it is needed due to a problem which arised later in the process. This issue will be discussed further down in the explanation. For now let's look at the properties of the Tool module. The Tool generated a random number with no decimal places and is then saved as the variable "key".

**Show variable tool properties**


As a third tool we added a Google Sheet with the function "Add a row". 

**Show headers of google sheet maybe and properties of google sheet tool**

The fourth tool added was also a google sheet with the function "Update a Cell".

**Show properties of 2nd google sheet tool**

To end the Integromat process the tool "Webhook response" is used to also define the Output which should be displayed after the process is run.

**show properties of webhook response**

### Step 3: Test Scenario on Postman

For this process also a POST request was used in Postman. The url generated in the Integromat is added in the POST request and the following standard Headers are added.

**Screenshot Postman Add MEdication HEader**

In the tab "Body" the the code below was entered. This concludes the implementation in Postman and only leaves the task to send the request. 

{"drugs":"Ibuprofen"}

After the request was sent we received the following message which shows that the request worked.

** Show postman screenshot result add medication**

### Step 4: Integrate API in Camunda Modeler

### Resources Add Medication Process










