### Box Cloud File Sharing Service

[The Epi Info iOS app allows records to be stored on the Box cloud file sharing service.](https://github.com/Epi-Info/Epi-Info-iOS/wiki/Box-Cloud-File-Sharing-Service)

The above link shows how a single record is stored as a Box file as it is submitted for storage on the device. The form's menu button allows the user to determine how Yes/No fields are coded when stored on Box, and it allows the user to send and retrieve all locally stored records to and from a Box repository.

For this tutorial, I have a short form called "Validation". Five records have been entered and stored in a Box folder, and six different records are stored on the local device. I will push the six local records to Box, and then pull all 11 records back to the local device.

The menu button is the button with three lines that is in the upper-right of the screen when a form is displayed.

![Form Designer](https://github.com/zfj4/Epi-Info-iOS/blob/master/Box_3871.PNG)<br>

When there is no Box connection, touching the menu button only displays two items: "Show Scanners" and "Cancel".

![Form Designer](https://github.com/zfj4/Epi-Info-iOS/blob/master/Box_3872.PNG)<br>

[Working with scanners is covered in detail in another tutorial.](https://github.com/Epi-Info/Epi-Info-iOS/wiki/Scanning-Values-to-Data-Entry-Fields) But touching "Show Scanners" will display the QR Scanner buttons next to text and number fields.

![Form Designer](https://github.com/zfj4/Epi-Info-iOS/blob/master/Box_3873.PNG)<br>

Now the top menu item has changed to "Hide Scanners".

![Form Designer](https://github.com/zfj4/Epi-Info-iOS/blob/master/Box_3874.PNG)<br>

And touching it removes the scanner buttons.

![Form Designer](https://github.com/zfj4/Epi-Info-iOS/blob/master/Box_3875.PNG)<br>

Establishing a Box connection is done with the menu button (three lines; upper-left) on the main menu screen.

![Form Designer](https://github.com/zfj4/Epi-Info-iOS/blob/master/Box_3876.PNG)<br>

And then by touching Connect to Box and following the steps.

![Form Designer](https://github.com/zfj4/Epi-Info-iOS/blob/master/Box_3877.PNG)<br>

The app tells us if a Box connection is established when a form is opened.

![Form Designer](https://github.com/zfj4/Epi-Info-iOS/blob/master/Box_3878.PNG)<br>

The five records already stored on Box.

![Form Designer](https://github.com/zfj4/Epi-Info-iOS/blob/master/Box_Files_1.png)<br>

The menu list when a Box connection is established. There are three additional items: "Box: No=2", "Send records to Box", and "Get records from Box."

By default, when a record is sent to Box, Yes/No fields code No as 0 and Yes as 1. The Android app codes No as 2, missing as 0, and Yes as 1. The iOS app can be told to code this way by tapping "Box: No=2". If that has already been tapped, then the menu item will change to "Box: No=0" and can be used to change back to the default codes. Codes revert to the default whenever a form is opened or re-opened.

![Form Designer](https://github.com/zfj4/Epi-Info-iOS/blob/master/Box_3879.PNG)<br>

Touching "Send records to Box" opens a dialog box to remind the user that this will send all locally-stored records to the Box folder whose name matches the form's name, and will overwrite any existing Box records having the same GlobalRecordID.

![Form Designer](https://github.com/zfj4/Epi-Info-iOS/blob/master/Box_3880.PNG)<br>

Touching "Send Records" continues the process and opens another dialog box informing us that the process is not instantaneous and is happening in the background.

![Form Designer](https://github.com/zfj4/Epi-Info-iOS/blob/master/Box_3881.PNG)<br>

Eleven records are now in the Box folder.

![Form Designer](https://github.com/zfj4/Epi-Info-iOS/blob/master/Box_Files_2.png)<br>

Six of them were just sent from the iPhone's database.

![Form Designer](https://github.com/zfj4/Epi-Info-iOS/blob/master/Box_3882.PNG)<br>

Now we will use "Get records from Box" to pull the eleven records, the 6 that are already on the iPhone plus the 5 that are not.

![Form Designer](https://github.com/zfj4/Epi-Info-iOS/blob/master/Box_3883.PNG)<br>

A dialog box warns us that this action will overwrite any records on the iPhone that have a GlobalRecordID matching a record being pulled from Box.

![Form Designer](https://github.com/zfj4/Epi-Info-iOS/blob/master/Box_3884.PNG)<br>

Another dialog box tells us that this process is not instantaneous and is happening in the background.

![Form Designer](https://github.com/zfj4/Epi-Info-iOS/blob/master/Box_3885.PNG)<br>

Now there are 11 records on the iPhone.

![Form Designer](https://github.com/zfj4/Epi-Info-iOS/blob/master/Box_3886.PNG)<br>

And the app's log, which can be opened from the Main Menu, lists the actions that have occurred.

![Form Designer](https://github.com/zfj4/Epi-Info-iOS/blob/master/Box_3887.PNG)<br>

[Home](https://github.com/Epi-Info/Epi-Info-iOS/wiki/)<br>