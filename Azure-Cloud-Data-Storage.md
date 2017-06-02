**THIS PAGE IS IN PROGRESS**

**Using the Epi Info iOS App with an Azure Cloud Data Table**<br>

The Epi Info app will always store the data that it collects in a SQLite table on the iPhone or iPad. With some additional steps, the app will also send data records to an Azure cloud table. Form there, the records may be read and analyzed by other Epi Info products.

The setup for this feature is a lengthy process, especially for the first use. Please use the following example as a guide.

<h4>Example</h4>

In this example, we create a simple form using Epi Info for Windows, send that form to an iPhone, and have it write records to an Azure table.

Create a form and name it "AzureDemo".<br>
![Epi Info Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/Azure/1_Form_Designer.png)

Notice that the AzureDemo form has one field labeled "ID". This is the one name that we cannot use as a field (variable) name if we are to use Azure data storage. Azure reserves this column name. It is okay to label a field "ID", but the Field Name must be something else.<br>
![Epi Info Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/Azure/2_ID_Properties.png)

Log in to the Microsoft Azure portal. (I already have several services but will start from the beginning for this example.) Click "App Services".<br>
![Epi Info Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/Azure/3_Azure_Portal_Root.png)

In App Services, click the plus (+) button.<br>
![Epi Info Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/Azure/4_App_Services_Screen.png)

In the large pane, scroll to the Mobile Apps section.<br>
![Epi Info Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/Azure/5_Create_Button.png)

Click the Mobile Apps button.<br>
![Epi Info Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/Azure/6_Mobile_App_Button.png)

Click the Create button.<br>
![Epi Info Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/Azure/7_Create_Button.png)

Give the App Service a name (CDCEpiInfo in this example). Create a new resource group with the same name, and be sure that "Pin to dashboard" is checked. Click the next Create button.<br>
![Epi Info Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/Azure/8_Name_and_Create.png)

The App Services is created. Notice the value of URL (circled). You will need this value when loading the form to the iOS device. Now scroll the middle pane and click the Easy Tables button.<br>
![Epi Info Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/Azure/9_App_Service_Info.png)
![Epi Info Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/Azure/10_Easy_Tables_Button.png)

Follow the directions to create Easy Tables/Easy APIs.<br>
![Epi Info Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/Azure/11_Need_to_Configure.png)

Again, click where it says "Click Here".<br>
![Epi Info Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/Azure/12_Connect_a_Database.png)

Click plus (+) to add a database connection.<br>
![Epi Info Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/Azure/13_Add_Data_Connection.png)

Configure required settings. Then create a new database.<br>
![Epi Info Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/Azure/14_Configure_Required_Settings.png)

Give it a name. Then configure the required settings.<br>
![Epi Info Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/Azure/15_Create_New_Database.png)

Create a new server with a name, login, and password.<br>
![Epi Info Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/Azure/16_Create_New_Server.png)

We recommend changing to the Free price tier.<br>
![Epi Info Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/Azure/17_Change_Price_Tier_to_Free.png)

Select Free and Apply.<br>
![Epi Info Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/Azure/18_Select_Free.png)

Now initialize the App.<br>
![Epi Info Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/Azure/19_Initialize_App.png)

In the App, scroll to and click "Easy tables". Then click plus (+) to add a table.<br>
![Epi Info Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/Azure/20_Scroll_to_Easy_Tables.png)

Important: Give the table the same name as your Epi Info form. Keep the other default settings and click OK.<br>
![Epi Info Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/Azure/21_Add_a_Table.png)

Click your newly-created table.<br>
![Epi Info Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/Azure/22_Table_Added.png)

Click "Edit script".<br>
![Epi Info Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/Azure/23_Table_Is_Empty.png)

Click on the .json file associated with your table and change the value of "softDelete" from true to false. (This will allow the iOS app to delete rows from the Azure table.<br>
![Epi Info Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/Azure/24_Change_SoftDelete.png)
![Epi Info Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/Azure/25_SoftDelete_False.png)

Final step to configure the App Service (this will not be necessary when adding more tables to this service): In the App Service overview, under Settings, click Application Settings.<br>
![Epi Info Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/Azure/26_App_Service_Application_Settings.png)

In the large pane, scroll to the app settings section. Type MS_SkipVersionCheck in the key field. Type true in the value field. Then click Save at the top of the pane.<br>
![Epi Info Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/Azure/27_Add_a_Setting.png)

The setting has been saved.<br>
![Epi Info Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/Azure/28_Setting_Added.png)

Now return to the overview of the App Service and notice the value of URL.<br>
![Epi Info Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/Azure/29_App_Service_Details.png)

Begin the process (detailed [here](https://github.com/Epi-Info/Epi-Info-iOS/wiki/Data-Collection)) to save the form to the iOS device.<br>
![Epi Info Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/Azure/30_Phone.png)

Touch the "MS Azure" button.<br>
![Epi Info Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/Azure/31_Phone.png)

This is where we enter that URL value, with one difference. The URL value begins with "http://". We need to type "**https**://" instead. Writes to Azure tables will not work with http.<br>
![Epi Info Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/Azure/32_Phone.png)

Touch the X to save the URL value and return to the previous screen.<br>
![Epi Info Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/Azure/33_Phone.png)

Touch the Save button to complete the process of storing the form on the device.<br>
![Epi Info Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/Azure/34_Phone.png)

The AzureDemo form can now be selected for data entry.<br>
![Epi Info Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/Azure/35_Phone.png)

Populate the fields and touch Submit.<br>
![Epi Info Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/Azure/36_Phone.png)

Notification that a row was added to the SQLite table on the device.<br>
![Epi Info Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/Azure/37_Phone.png)

Notification that a write to the Azure table was attempted. The Activity Log will tell us if this was successful. The Error Log will tell us if it was not.<br>
![Epi Info Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/Azure/38_Phone.png)

To view the logs, return to the Main Menu and touch the button in the top-left that looks like three lines.<br>
![Epi Info Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/Azure/39_Phone.png)

The Activity Log shows two events: a row added to the local database table, and an item inserted into the Azure table.<br>
![Epi Info Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/Azure/40_Phone.png)

We can check our Azure table and see that it now has one record.<br>
![Epi Info Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/Azure/41_Record_Added.png)

If we have records on the iOS device that are not in the Azure table (this could have happened if we submitted records without internet connectivity), we can upload/update them all at once by going to the upload data screen and touching "Upload Data to Cloud".<br>
![Epi Info Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/Azure/42_Phone.png)

Again, the logs will tell us if this was successful.<br>
![Epi Info Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/Azure/43_Phone.png)

The Activity Log now tells us that one item was found and then updated, and that one item was inserted.<br>
![Epi Info Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/Azure/44_Phone.png)

Now there are two records in the Azure table.<br>
![Epi Info Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/Azure/45_Batch_Record_Added.png)

Now that I have an App Service configured, I can add more tables to it by clicking the App Service's Easy Tables button. Remember to change the value of softDelete in the .json file for each new table.<br><br>

[Home](https://github.com/Epi-Info/Epi-Info-iOS/wiki/)<br>