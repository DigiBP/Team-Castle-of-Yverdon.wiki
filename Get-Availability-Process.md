# Get Availability Process: Service Integration

Now, that we entered the medication we search in the previous process, we would like to know in which pharmacy it is available - based on the ZIP-code we entered in the registration process. 

The **Get Availability Process** sends the medicine's availability back to the customer (after it was stored on the Google Sheet, see in the [**Add Medication Process**](https://github.com/DigiBP/Team-Castle-of-Yverdon/wiki/Add-Medication-Process)). In the following steps below, it is described how this service was integrated using Integromat, Postman, and Camunda Modeler.

<img src="https://user-images.githubusercontent.com/73234383/101750791-c99bbc00-3acf-11eb-9406-6e6d3a89311c.png" width="1000" />

**Content**:
* [Step 1: Data Structure for the Availability of Medications](https://github.com/DigiBP/Team-Castle-of-Yverdon/wiki/Get-Availability-Process#step-1-data-structure-for-the-availability-of-medications)
* [Step 2: Create API in Integromat](https://github.com/DigiBP/Team-Castle-of-Yverdon/wiki/Get-Availability-Process#step-2-create-api-in-integromat)
* [Step 3: Test Scenario on Postman](https://github.com/DigiBP/Team-Castle-of-Yverdon/wiki/Get-Availability-Process#step-3-test-scenario-on-postman)
* [Step 4: Integrate API in Camunda Modeler](https://github.com/DigiBP/Team-Castle-of-Yverdon/wiki/Get-Availability-Process#step-4-integrate-api-in-camunda-modeler)

## Step 1: Data Structure for the Availability of Medications

Before starting with creating the API and the Integration of Camunda and Integromat, we defined the structure of the data we will use as the outcome of this process, the **availability**:

1. We created an overview of medications, pharmacies, the user's ZIP-Code and City *4053, Basel*, and the availability (see spreadsheet MedicineList, [Availability_Medicine](https://docs.google.com/spreadsheets/d/1kbUy1Ex79JcaqslG_-_HyvrQcW24TcFzvxod2iRRp9g/edit?usp=sharing)). 

<img src="https://user-images.githubusercontent.com/73234383/101771495-52275600-3aea-11eb-9813-ce0c74c4a373.png" width="500" />

2. In the MedicineList ([Availability4User](https://docs.google.com/spreadsheets/d/1kbUy1Ex79JcaqslG_-_HyvrQcW24TcFzvxod2iRRp9g/edit?usp=sharing)), we take the profile list [Profile]() look up the pharmacy, City, ZIP-Code, and availability in the [Availability_Medicine](https://docs.google.com/spreadsheets/d/1kbUy1Ex79JcaqslG_-_HyvrQcW24TcFzvxod2iRRp9g/edit?usp=sharing). The *outcome* will be the response the user will receive, it is concatenated as followed 
* if Availability = **No**, then it shows "***Medication** is not available at **Pharmacy Name**.*"
* if Availability = **Yes**, then it shows "***Pharmacy Name** is your closest pharmacy in **City, ZIP-Code**. **Medication** is not available at **Pharmacy Name**.*"

Below, both examples are shown in the screenshot.

<img src="https://user-images.githubusercontent.com/73234383/101771180-d200f080-3ae9-11eb-8159-1e91d2b3fb37.png" width="1000" />

## Step 2: Create API in Integromat

The implementation of an Integromat scenario was built with five services. In comparison to the Pizza Service, we added an additional service that reads a specific value (key) and then, similar to VLOOKUP. It searches in the next service the appropriate row. The scenario is closed again with a webhook response, as we work with the GET method in the *Get Availability Process*.

<img src="https://user-images.githubusercontent.com/73234383/101773813-936d3500-3aed-11eb-9546-0f71a166ea7b.png" width="1000" />

* As described in the previous processes, we also started the Integromat scenario by creating an API with the service webhook using the option **custom webhook**. With the URL `https://hook.integromat.com/srxj3e32nbr4wda3442fuqv5j3d1z3ks` we can read the data from the Google Sheet. (which we are quickly checking in Postman in Step 2). The URL allows us to connect the services and processes and automate them: 

<img src="https://user-images.githubusercontent.com/73234383/101773817-949e6200-3aed-11eb-91db-422db315a804.png" width="500" />

* The second service is the **Google Sheets - Get a Cell**. In this service, we **get** the cell's value, which has been freshly updated in the [Add Medication Process](https://github.com/DigiBP/Team-Castle-of-Yverdon/wiki/Add-Medication-Process)). This means that each newly added medication creates a unique key, which (1) is stored in the user's profile list and (2) the cell A1 always holds the newest key in the [Google Sheet](https://docs.google.com/spreadsheets/d/1kbUy1Ex79JcaqslG_-_HyvrQcW24TcFzvxod2iRRp9g/edit#gid=699696812):

<img src="https://user-images.githubusercontent.com/73234383/101774939-0f1bb180-3aef-11eb-9ce4-287bf9aa61cb.png" width="500" />

* Now, as the key holds the connection to the newest added medication, we will search the row by using this key in the [Availability4User](https://docs.google.com/spreadsheets/d/1kbUy1Ex79JcaqslG_-_HyvrQcW24TcFzvxod2iRRp9g/edit?usp=sharing) spreadsheet: We set the filter to **City, ZIP-Code exists**, and **key** (which we copied from the profile list) **is equal to the "7. Value" (key)** (from Google Sheets - Get a Cell).

<img src="https://user-images.githubusercontent.com/73234383/101773821-95cf8f00-3aed-11eb-90a0-e8e5731e0459.png" width="500" />

* So far, we were able to retrieve the key (in this example the key-value is 845) and use it to search the appropriate row. With the row number, we can refer to the outcome (column F) in this row and aggregate its text.  

<img src="https://user-images.githubusercontent.com/73234383/101773824-96682580-3aed-11eb-919a-f7d8e75ab10a.png" width="500" />

* The **webhook response** is necessary, as we want to send the outcome as an output to the user. Therefore, we set the body (see below), in which **4.text** refers to the aggregated text, e.g. *NeoCitran is not available at Amavita Apotheke Gundeli.*.
```
{
"medicationList":"{{4.text}}"
}
```
<img src="https://user-images.githubusercontent.com/73234383/101773826-96682580-3aed-11eb-99fc-6e7c54946487.png" width="500" />

## Step 3: Test Scenario on Postman

Using Postman allows us to test the URL `https://hook.integromat.com/srxj3e32nbr4wda3442fuqv5j3d1z3ks` and whether it will send the response successfully. Luckily, in our case, it worked, and it sends the response: *NeoCitran is not available at Amavita Apotheke Gundeli.*.
```
{
"medicationList":"NeoCitran is not available at Amavita Apotheke Gundeli"
}
```
<img src="https://user-images.githubusercontent.com/73234383/101781513-32972a00-3af8-11eb-8e1d-46ce7ec88079.png" width="750" />

## Step 4: Integrate API in Camunda Modeler

Having successfully created an API connected to a data structure on Google Sheets, which both seem to be running, and having an HTTP GET request in place, we implement the service integration with the Camunda Modeler. For this, we copied the GET URL and pasted into the service task **Show Availability**. Then we deployed the process to the team's instantiation:

* Deployment endpoint: `https://castle-of-yverdon.herokuapp.com/rest/deployment/create`
<img src="https://user-images.githubusercontent.com/73234383/101783267-578c9c80-3afa-11eb-83de-5e934aa2284a.png" width="750" />

The results of our process and prototype are shown and described in the next chapter [**Camunda Tasklist (HerokuApp)**](https://github.com/DigiBP/Team-Castle-of-Yverdon/wiki/Results-shown-in-Camunda-Tasklist--(HerokuApp)) and [**myMedication - Building a Prototype**](https://github.com/DigiBP/Team-Castle-of-Yverdon/wiki/Prototype).


[Go up again](https://github.com/DigiBP/Team-Castle-of-Yverdon/wiki/Get-Availability-Process)