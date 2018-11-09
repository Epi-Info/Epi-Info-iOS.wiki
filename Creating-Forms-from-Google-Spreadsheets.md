### Creating Forms from Google Spreadsheets
### (This feature is coming soon to the Epi Info iOS app.)

The Epi Info iOS app now offers the user the ability to create data collection forms, with a growing subset of features, from Google Spreadsheets. With a properly structured and shared Google Spreadsheet file, described below, a user may now create a single-page data collection form without using Epi Info for Windows.

(The structure of the Spreadsheet is important. Please contact the Epi Info Help Desk if you need further assistance.)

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

The values for sex are listed on Sheet3; and the values for hospitalized are listed on Sheet4. *Notice that for all values lists, the actual values begin on Row 2. The routine that reads the Google Spreadsheet expects Row 1 to be column headers.*

Use this template as a guide for creating a Google Spreadsheet containing the information about the form you wish to create. Then change the Spreadsheet's share setting to Public, and publish the form.

To change the Spreadsheet's share setting, click the blue button at the top-right of the page. Then click "On - public on the web"

![Epi Info Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/Google_Sheet_Method_Spreadsheet_3.png)<br>

Then click "Save". The next screen will display the link to be pasted into the text area on the Epi Info iOS app. In this example, the link is
https://docs.google.com/spreadsheets/d/1cpmxQDFAMGO5zNTj15iaN8VN8H0SiluffEyqqLmanQg/edit?usp=sharing

![Epi Info Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/Google_Sheet_Method_Spreadsheet_4.png)<br>

Now the Spreadsheet is Public. It must also be Published. Click File -> Publish to the web...

![Epi Info Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/Google_Sheet_Method_Spreadsheet_5.png)<br>

Then click "Publish".

![Epi Info Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/Google_Sheet_Method_Spreadsheet_6.png)<br>

This will display a window with another link. This is *NOT* the link to be pasted into the app. Ignore it and click the X to close this window.

![Epi Info Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/Google_Sheet_Method_Spreadsheet_7.png)<br>

Now email or text the correct link to your iOS device, if necessary, and paste it into the text area and click Make Form.

![Epi Info Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/Google_Sheet_Method_iPhone_Image_3.PNG)<br>

It will take a few seconds to create the form. During this time, the text area will say "Processing...".

![Epi Info Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/Google_Sheet_Method_iPhone_Image_4.PNG)<br>

When the process completes, the text area will display a message indicating whether the form creation was successful.

![Epi Info Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/Google_Sheet_Method_iPhone_Image_5.PNG)<br>

The form is now available for selection on the Enter Data menu screen.

![Epi Info Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/Google_Sheet_Method_iPhone_Image_6.PNG)<br>

When a form is created with this method, it will be re-created from the Google Spreadsheet each time it is opened. This allows any changes to be included when the form is displayed.

![Epi Info Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/Google_Sheet_Method_iPhone_Image_7.PNG)<br>

The form is displayed:

![Epi Info Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/Google_Sheet_Method_iPhone_Image_8.PNG)<br>

[Home](https://github.com/Epi-Info/Epi-Info-iOS/wiki/)<br>