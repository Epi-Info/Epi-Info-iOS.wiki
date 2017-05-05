## Using Check Code in Epi Info for iOS

Epi Info for iOS now supports a subset of the Check Code available in Epi Info for Windows. Supported features include:
* IF-THEN-ELSE
* ASSIGN
* CLEAR
* ENABLE/DISABLE

For an example of using Check Code in the iOS app, see the form called Sample_EColiFoodHistory that is now [included as a sample form](https://github.com/Epi-Info/Epi-Info-iOS/wiki/Sample-Forms). (EColi is one of several sample projects that are packaged with Epi Info for Windows.)

FoodHistory Check Code may be opened and viewed by clicking the Check Code button in Form Designer (in Epi Info for Windows):<br>
![Epi Info Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/EColiFoodHistoryInFormDesigner1.png)

It includes tasks such as conditionally Assigning field values, computing the Epi Week of a date, and computing Age when Date of Birth is entered:<br>
![Epi Info Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/EColiFoodHistoryCheckCode0.png)
![Epi Info Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/EColiFoodHistoryCheckCode1.png)

Try it! Open the Sample_EColiFoodHistory form on an iPhone or iPad and enter some values. Enter a date for Date of Interview:<br>
![Epi Info Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/ECFHiOS0.PNG)

Then enter a date for DOB and notice that the app computes Age:<br>
![Epi Info Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/ECFHiOS1.PNG)

Select a few different values for Race and notice that selecting a value causes any previously-selected value to de-select. This is not basic checkbox behavior. This is Check Code:<br>
![Epi Info Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/ECFHiOS2.PNG)

Enter a date for Symptom Onset Date and notice that the app computes the Onset Week using Check Code's EPIWEEK function:<br>
![Epi Info Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/ECFHiOS3.PNG)

[Home](https://github.com/Epi-Info/Epi-Info-iOS/wiki/)<br>