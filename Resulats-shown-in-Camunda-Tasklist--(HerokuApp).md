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

<img src="https://user-images.githubusercontent.com/62790943/102458606-c4e18580-4044-11eb-9b9e-4fbb5d9e2243.png" width="800" />


The next task is then opened which is called "create account". This also relates to the Login Process where the forms were implemented with the information that is needed for a new user. Expemlatory data has been added to complete the process.

<img src="https://user-images.githubusercontent.com/62790943/102458672-e0e52700-4044-11eb-8f52-3c72995d1128.png" width="800" />


As soon as the user has been registered the task "Type name of medication" is started. The user has to insert the medication he/she is looking for and the availability will be checked in the background. 

<img src="https://user-images.githubusercontent.com/62790943/102458698-eb9fbc00-4044-11eb-954e-0f5e8a95afc7.png" width="800" />


The following output will then be displayed to firsly show the closest apothecary and secondly whether the entered medication is available at this location. This ends the to-be process we deployed into the Camunda Tasklist. 

<img src="https://user-images.githubusercontent.com/62790943/102458741-f8bcab00-4044-11eb-8a9a-f9b117243ed0.png" width="800" />
<img src="https://user-images.githubusercontent.com/62790943/102458783-040fd680-4045-11eb-9349-a7a1003c357d.png" width="800" />

For more information on how we plan to further extend this project in the future, please have a look at the [Future Implementations](https://github.com/DigiBP/Team-Castle-of-Yverdon/wiki/Future-Implementation).
