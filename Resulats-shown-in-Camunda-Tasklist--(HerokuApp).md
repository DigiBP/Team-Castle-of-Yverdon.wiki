# Results in Camunda Tasklist

After the successful integration of the Service Task we deployed the to-be model to the Camunda Tasklist in the Herokuapp. The url which was used for the deployment as well as the Login Credentials are listed below.

**url:**
```
https://castle-of-yverdon.herokuapp.com/app/tasklist/default/#/login
```

**Login Credentials:**
```
username: demo
Password: demo
```

When starting a new process, the first task that is displayed is "Existing User". This is the task which we integrated in the Login Process. As e default it's set that the user is existing. However in this presentaiton we will show the process for a new user without an account. There fore we disselect the option and complete the task. 

**Camunda 2**

The next task is then opened which is called "create account". This also relates to the Login Process where the forms were implemented with the information that is needed for a new user. Expemlatory data has been added to complete the process.

**Camunda 4 **

As soon as the user has been registered the task "Type name of medication" is started. The user has to insert the medication he/she is looking for and the availability will be checked in the background. 

**Camunda 5 **

The following output will then be displayed to firsly show the closest apothecary and secondly whether the entered medication is available at this location. This ends the to-be process we deployed into the Camunda Tasklist. 





