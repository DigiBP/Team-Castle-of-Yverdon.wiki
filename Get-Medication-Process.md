# Get Medication Process: Service Integration

The **Get Medication Process** sends the typed medication back to the customer after it was stored on the Google Sheet (see in the [**Add Medication Process**](https://github.com/DigiBP/Team-Castle-of-Yverdon/wiki/Add-Medication-Process)). In the following steps below it is described, how this service was integrated using Integromat, Postman, and Camunda Modeler.

![FullProcess-GetMedicationProcess](https://user-images.githubusercontent.com/73234383/101750791-c99bbc00-3acf-11eb-9406-6e6d3a89311c.png)

## Step 1: Data Structure for the Availability of Medications

Before starting with the API and the Integration of Camunda and Integromat, we define the structure of the data we will use as the outcome of the process, the availability:

1. We created an overview of medications, pharmacies, the user's ZIP-Code and City *4053, Basel*, and the availability (see spreadsheet MedicineList, [Availability_Medicine](https://docs.google.com/spreadsheets/d/1kbUy1Ex79JcaqslG_-_HyvrQcW24TcFzvxod2iRRp9g/edit?usp=sharing)). 

![GoogleSheet_Availability_Medicine](https://user-images.githubusercontent.com/73234383/101771495-52275600-3aea-11eb-9813-ce0c74c4a373.png)

2. In the MedicineList, [Availability4User](https://docs.google.com/spreadsheets/d/1kbUy1Ex79JcaqslG_-_HyvrQcW24TcFzvxod2iRRp9g/edit?usp=sharing), we take the profile list [Profile]() look up the pharmacy, City, ZIP-Code, and availability in the [Availability_Medicine](https://docs.google.com/spreadsheets/d/1kbUy1Ex79JcaqslG_-_HyvrQcW24TcFzvxod2iRRp9g/edit?usp=sharing). The *outcome* will be the response the user will receive, it is concatenated as followed 
* if Availability = **No**, then it shows "***Medication** is not available at **Pharmacy Name**.*"
* if Availability = **Yes**, then it shows "***Pharmacy Name** is your closest pharmacy in **City, ZIP-Code**. **Medication** is not available at **Pharmacy Name**.*"

Below, both examples are shown in the screenshot.

![GoogleSheet_Availability4User](https://user-images.githubusercontent.com/73234383/101771180-d200f080-3ae9-11eb-8159-1e91d2b3fb37.png)

## Step 2: Integromat

As described in the previous processes, we also started the Integromat scenario by creating an API with the module **custom webhook**. With the URL `https://hook.integromat.com/srxj3e32nbr4wda3442fuqv5j3d1z3ks` we can read the data from the Google Sheet. (which we are quickly checking in Postman in Step 2). The URL allows us to connect the services and processes and automate them.

![Integromat_CustomerWebhook](https://user-images.githubusercontent.com/73234383/101754437-0669b200-3ad4-11eb-9132-5527724352ae.png)

The second module is the **Google Sheets - Get a Cell**. In this module, we *get* the cell, in which the freshly updated key from the [**Add Medication Process**](https://github.com/DigiBP/Team-Castle-of-Yverdon/wiki/Add-Medication-Process)) is stored in. Each new medication is stored with the user in the profile list in the cell A1 in the Google Sheet's spreadsheet [MedicineList](https://docs.google.com/spreadsheets/d/1kbUy1Ex79JcaqslG_-_HyvrQcW24TcFzvxod2iRRp9g/edit#gid=699696812).

Now, as we have the updated key, we can search in the Google Sheet, where we set up the medication's availability.  

![Overview_GetMedicationProcess](https://user-images.githubusercontent.com/73234383/101751466-96a5f800-3ad0-11eb-9001-3ab1e327709d.png)


## Step 3: Postman


## Step 4: Integrate API in Camunda Modeler