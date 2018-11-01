### Creating Forms from Google Spreadsheets
### (This feature is coming soon to the Epi Info iOS app. This wiki page is under construction.)

The Epi Info iOS app now offers the user the ability to create data collection forms, with a growing subset of features, from Google Spreadsheets. With a properly structured and shared Google Spreadsheet file, described below, a user may now create a single-page data collection form without using Epi Info for Windows.

The Enter Data menu screen now features a "Create form from Google sheet" button.

![Epi Info Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/Google_Sheet_Method_iPhone_Image_1.PNG)<br>

Touching this button opens the below screen. Paste the full link to the publicly-shared and published Google Spreadsheet into the text area and touch the Make Form button.

![Epi Info Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/Google_Sheet_Method_iPhone_Image_2.PNG)<br>

A sample Google Spreadsheet can be found [here](https://docs.google.com/spreadsheets/d/1cpmxQDFAMGO5zNTj15iaN8VN8H0SiluffEyqqLmanQg/edit?usp=sharing).

It has a main sheet called Sheet1, another sheet called DataTypes, and also a Sheet2, Sheet3, and Sheet4.

Sheet1 has a row for each data field to be displayed on the form, with columns for the Prompt Text, Variable Name, Variable Type, and the name of the sheet containing the field's values if applicable. (There are also columns for whether the column is required and for producing Check Code GOTO statements. But these are not operational yet.)

The DataTypes sheet lists the types of fields allowed in Sheet1's Question_Type column.

The other sheets contain lists of values present in Epi Info Legal Values and Options fields or Groups of Checkboxes.

Here is an image of this sample spreadsheet's Sheet1.

![Epi Info Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/Google_Sheet_Method_Spreadsheet_1.png)<br>

Sheet1 indicates that the names and prompts for the Checkboxes in the eaten_foods group are listed on Sheet2:

![Epi Info Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/Google_Sheet_Method_Spreadsheet_2.png)<br>
![Epi Info Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/Google_Sheet_Method_Spreadsheet_3.png)<br>
![Epi Info Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/Google_Sheet_Method_Spreadsheet_4.png)<br>

https://docs.google.com/spreadsheets/d/1cpmxQDFAMGO5zNTj15iaN8VN8H0SiluffEyqqLmanQg/edit?usp=sharing
<br><br>
![Epi Info Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/Google_Sheet_Method_Spreadsheet_5.png)<br>
![Epi Info Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/Google_Sheet_Method_Spreadsheet_6.png)<br>
![Epi Info Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/Google_Sheet_Method_Spreadsheet_7.png)<br>
![Epi Info Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/Google_Sheet_Method_iPhone_Image_3.PNG)<br>
![Epi Info Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/Google_Sheet_Method_iPhone_Image_4.PNG)<br>
![Epi Info Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/Google_Sheet_Method_iPhone_Image_5.PNG)<br>
![Epi Info Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/Google_Sheet_Method_iPhone_Image_6.PNG)<br>
![Epi Info Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/Google_Sheet_Method_iPhone_Image_7.PNG)<br>
![Epi Info Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/Google_Sheet_Method_iPhone_Image_8.PNG)<br>

[Home](https://github.com/Epi-Info/Epi-Info-iOS/wiki/)<br>