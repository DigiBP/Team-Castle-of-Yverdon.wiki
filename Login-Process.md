# Login Process: Service Integration
The Login Process is the first step in digitalizing the to-be Model we defined. In the following steps a detailed description is given on how the process has been integrated using Integromat, Postman, and Camunda Modeler.

**Content**:
* [Step 1: Camunda Modeler](https://github.com/DigiBP/Team-Castle-of-Yverdon/wiki/Login-Process/_edit#step-1-camunda-modeler)
* [Step 2: Create API in Integromat](https://github.com/DigiBP/Team-Castle-of-Yverdon/wiki/Login-Process/_edit#step-2-create-api-in-integromat)
* [Step 3: Test Scenario on Postman](https://github.com/DigiBP/Team-Castle-of-Yverdon/wiki/Login-Process/_edit#step-3-test-the-scenario-in-postman)
* [Step 4: Integrate API in Camunda Modeler](https://github.com/DigiBP/Team-Castle-of-Yverdon/wiki/Login-Process/_edit#step-4-integrate-api-in-camunda-modeler)
* [Resources Login Process](https://github.com/DigiBP/Team-Castle-of-Yverdon/wiki/Login-Process/_edit#resources-login-process)

## Step 1: Camunda Modeler
As a first step the process has to be implemented in the Camunda Modeler. The process we describe here is marked in the model below.
<img src="https://user-images.githubusercontent.com/62790943/101980599-ca1a8b00-3c66-11eb-9063-8c9bfca8adf3.png" width="2000" />

To start the process a boolean variable was used to determine if the person accessing the process is an existing user or if a new account has to be created. This was achieved by using the following expression after the gateway.

![LoginBoolean](https://user-images.githubusercontent.com/62790943/101613297-e373cb00-3a0b-11eb-8f11-d822411c909c.png)

When choosing the option "No" a new account will be created. In the following User Task "create account" we added a list of forms to get the necessary information from the customer.

Forms implemented in "create account":
* firstname
* lastname
* address
* ZIPCode
* City
* eMail
* Password

![LoginForms](https://user-images.githubusercontent.com/62790943/101613421-08683e00-3a0c-11eb-941e-169118a55238.png)

## Step 2: Create API in Integromat

As a first step for the Service Integration using Integromat a Google Sheet with the same variables as the form in Camunda was built. 

![GoogleSheetProfileListHeaders](https://user-images.githubusercontent.com/62790943/101752964-63fcff00-3ad2-11eb-980f-fd97bbf7a130.png)

As soon as the Google Sheet is ready the next step is to start a new scenario in Integromat. In the following description each tool used is described and explained how it's beneficial to the process.
<img src="https://user-images.githubusercontent.com/62790943/101756368-3c0f9a80-3ad6-11eb-934f-57e9a841af6f.png" width="1500" />

For the Integromat process a "Custom Webhook" Module was used to start. We added a new Webhook name "login-myMedication". This module was then connected to the Google Sheet which we already prepared in the step above. The module used was "Add row" in order to extend the Google Sheet by a row every time a new user registers. All the required fields were filled out as per the screenshot below.

<img src="https://user-images.githubusercontent.com/62790943/101980631-106fea00-3c67-11eb-945d-32cc369da273.png" width="500" />

Integromat has to be linked to the Google Sheet which was created and all the values have to be defined as shown in the following screenshot.

<img src="https://user-images.githubusercontent.com/62790943/101980663-457c3c80-3c67-11eb-87ed-b962e4d1e77a.png" width="500" />

As a third module the "Text Aggregator" was used to put all the information in one file.

<img src="https://user-images.githubusercontent.com/62790943/101980681-6cd30980-3c67-11eb-9eb3-3fe8f2e84ecd.png" width="500" />


To end the process the module "Webhook response" was used which determines how the output is displayed.

<img src="https://user-images.githubusercontent.com/62790943/101980703-90964f80-3c67-11eb-9f80-8d8dcdf62385.png" width="500" />

## Step 3: Test the scenario in Postman
To test the url and see if the process works we used Postman. The url from the first Webhook was copied and then pasted in the Postman in a POST request. In the tab "Header" the standard Key "Content-Type" with the value "application/json" was added. 

![PostmanPostLogin1](https://user-images.githubusercontent.com/62790943/101613561-3057a180-3a0c-11eb-9a51-e0fa6486398d.png)

In the tab "Body" the relevant code was implemented to see if the variables are connected. When sending the request we received the following output and could start implementing the process into Camunda.

```
{
 "firstname": "Peter",
 "lastname": "Muster",
 "address": "Strasse 1",
 "ZIPCode": "4055",
 "City": "Basel",
 "eMail": "peter@muster.ch",
 "Password": "Password"
}
```

## Step 4: Integrate API in Camunda Modeler
Now that the Service Integration is set up this can be implemented in the Camunda Modeler. The following properties were added in the Service Task "LoginData". There we used the Implementation "Connector". The following Input Parameters were added to connect Camunda to Integromat.

* url. For the Script the following Code was used:

`https://hook.integromat.com/6uf91j5w9dc7aju2d8vhe8sm0rzajivp`

<img src="https://user-images.githubusercontent.com/62790943/102012707-433fde00-3d4c-11eb-9038-e4abeb2250fd.png" width="250" />

* payload

`out = JSON.stringify({"firstname": firstname,"lastname": lastname,"address": address,"ZIPCode": ZIPCode,"City": City,"eMail": eMail,"Password": Password
});`

<img src="https://user-images.githubusercontent.com/62790943/102012712-50f56380-3d4c-11eb-997c-d78b8be3e49a.png" width="250" />

* headers

<img src="https://user-images.githubusercontent.com/62790943/102012718-5a7ecb80-3d4c-11eb-97e0-f49211bcfd2e.png" width="250" />

* method

<img src="https://user-images.githubusercontent.com/62790943/102012724-64a0ca00-3d4c-11eb-8032-ccc9d4b194b8.png" width="250" />


The whole process was then deployed to the Herokuapp and tested and works as planned. From this we went on the digitalize the process further.

## Resources Login Process
Integromat Blueprint Login Process
Postman Login Process