# Get Medication Process: Service Integration

The **Get Medication Process** sends the typed medication back to the customer after it was stored on the Google Sheet (see in the [**Add Medication Process**](https://github.com/DigiBP/Team-Castle-of-Yverdon/wiki/Add-Medication-Process)). In the following steps below it is described, how this service was integrated using Integromat, Postman, and Camunda Modeler.

![FullProcess-GetMedicationProcess](https://user-images.githubusercontent.com/73234383/101750791-c99bbc00-3acf-11eb-9406-6e6d3a89311c.png)

## Step 1: Integromat

As described in the previous processes, we also started the Integromat scenario by creating a webhook module, a **customer webhook**, with the URL `https://hook.integromat.com/srxj3e32nbr4wda3442fuqv5j3d1z3ks` (which we are quickly checking in Postman in Step 2). The URL allows us to connect the services and processes and automate them.

![Integromat_CustomerWebhook](https://user-images.githubusercontent.com/73234383/101754437-0669b200-3ad4-11eb-9132-5527724352ae.png)

The second module is the **Google Sheets - Get a Cell**. In this module, we *get* the cell, in which the freshly updated key from the [**Add Medication Process**](https://github.com/DigiBP/Team-Castle-of-Yverdon/wiki/Add-Medication-Process)) is stored in. Each new medication is stored with the user in the profile list in the cell A1 in the Google Sheet's spreadsheet [MedicineList](https://docs.google.com/spreadsheets/d/1kbUy1Ex79JcaqslG_-_HyvrQcW24TcFzvxod2iRRp9g/edit#gid=699696812).

Now, as we have the updated key, we can search for the row 

![Overview_GetMedicationProcess](https://user-images.githubusercontent.com/73234383/101751466-96a5f800-3ad0-11eb-9001-3ab1e327709d.png)

 