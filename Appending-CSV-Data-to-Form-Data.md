### Appending CSV Data to Form Data

Sometimes we have data stored in a format other than Epi Info that we need to add to an Epi Info form's data. This tutorial assumes a form called Hospital_Address and a CSV dataset called Hospital_or.csv. Each has the same column names in the same order.<br>

First email the Form Template (XML) and CSV file to an address that can be opened from the iOS device. These steps are described in greater detail [here](https://github.com/Epi-Info/Epi-Info-iOS/wiki/Data-Collection) and [here](https://github.com/Epi-Info/Epi-Info-iOS/wiki/Import-and-Analyze-Data), and are briefly included below.<br>

From the view of the Form Template XML, touch the Up Arrow.<br>

![Hospital_Address.xml Form Template](https://github.com/zfj4/Epi-Info-iOS/blob/master/Append_Data_Step0.png)<br><br>
Touch the Epi Info icon.<br><br>
![temp](https://github.com/zfj4/Epi-Info-iOS/blob/master/Append_Data_Step1.png)<br><br>
See a display of the Form's fields and touch "Save".<br><br>
![temp](https://github.com/zfj4/Epi-Info-iOS/blob/master/Append_Data_Step2.png)<br><br>
Accept the default Form name or enter a different one. Ensure that the Form name and CSV file name do not match. Touch the "Save" button.<br><br>
![temp](https://github.com/zfj4/Epi-Info-iOS/blob/master/Append_Data_Step3.png)<br><br>
Back in the email app: from the view of the CSV data, touch the up arrow.<br><br>
![temp](https://github.com/zfj4/Epi-Info-iOS/blob/master/Append_Data_Step4.png)<br><br>
Touch the Epi Info icon. (You may need to touch the More icon to find the Epi Info icon.)<br><br>
![temp](https://github.com/zfj4/Epi-Info-iOS/blob/master/Append_Data_Step5.png)<br><br>
Touch the Epi Info icon.<br><br>
![temp](https://github.com/zfj4/Epi-Info-iOS/blob/master/Append_Data_Step6.png)<br><br>
Keep or edit the name of the SQLite data table to be copied from the CSV data and stored on the iOS device. Ensure that this name is different from the form's name. Touch "Save".<br><br>
![temp](https://github.com/zfj4/Epi-Info-iOS/blob/master/Append_Data_Step7.png)<br><br>
Saving may take several seconds depending on the size of the CSV file. The status will update as percent complete.<br><br>
![temp](https://github.com/zfj4/Epi-Info-iOS/blob/master/Append_Data_Step8.png)<br><br>
Return to the Enter Data screen and open the new form. New forms do not have a corresponding data table until a record is entered. So we must create a table by entering a temporary record.<br><br>
![temp](https://github.com/zfj4/Epi-Info-iOS/blob/master/Append_Data_Step9.png)<br><br>
Enter a value into one of the fields and touch "Save".<br><br>
![temp](https://github.com/zfj4/Epi-Info-iOS/blob/master/Append_Data_Step10.png)<br><br>
![temp](https://github.com/zfj4/Epi-Info-iOS/blob/master/Append_Data_Step11.png)<br><br>
Return to the Main Menu and touch the Analyze Data button.<br><br>
![temp](https://github.com/zfj4/Epi-Info-iOS/blob/master/Append_Data_Step12.png)<br><br>
Touch "Set Data Source".<br><br>
![temp](https://github.com/zfj4/Epi-Info-iOS/blob/master/Append_Data_Step13.png)<br><br>
Touch "Use SQL Tool"<br><br>
![temp](https://github.com/zfj4/Epi-Info-iOS/blob/master/Append_Data_Step14.png)<br><br>
This opens a view with a large text area for SQL Code and buttons for Submit, Recall (previous submissions), and Clear. There is a question mark icon for help. Results are displayed below these buttons.<br><br>
![temp](https://github.com/zfj4/Epi-Info-iOS/blob/master/Append_Data_Step15.png)<br><br>
Select and insert the rows from hospital_or, which is the SQLite table created from the CSV file, into hospital_address, which is the SQLite table behind the Hospital_Address Form. The first column of tables associated with Forms is a Global Record Id. The CSV file does not contain this column so we create it with the uuid() function in the SELECT clause.<br><br>
![temp](https://github.com/zfj4/Epi-Info-iOS/blob/master/Append_Data_Step16.png)<br><br>
After the records have been inserted, return to the Hospital_Address Form and delete the temporary record.<br><br>
![temp](https://github.com/zfj4/Epi-Info-iOS/blob/master/Append_Data_Step17.png)<br><br>
Load it from the list of existing records and touch the Trash icon to delete it.<br><br>
![temp](https://github.com/zfj4/Epi-Info-iOS/blob/master/Append_Data_Step18.png)<br><br>
Confirm the deletion.<br><br>
![temp](https://github.com/zfj4/Epi-Info-iOS/blob/master/Append_Data_Step19.png)<br><br>
![temp](https://github.com/zfj4/Epi-Info-iOS/blob/master/Append_Data_Step20.png)<br><br>
Only real records are now in the database.<br><br>
![temp](https://github.com/zfj4/Epi-Info-iOS/blob/master/Append_Data_Step21.png)<br><br>
![temp](https://github.com/zfj4/Epi-Info-iOS/blob/master/Append_Data_Step22.png)<br><br>
These records can be edited and analyzed on the iOS device or packaged into a Sync File for transport to Epi Info 7 for Windows.<br>

[Home](https://github.com/Epi-Info/Epi-Info-iOS/wiki/)