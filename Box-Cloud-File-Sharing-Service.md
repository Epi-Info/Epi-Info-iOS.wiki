### Box Cloud File Sharing Service

The Epi Info iOS app allows records to be stored on the Box cloud file sharing service.

> **Start with the Box Dashboard for best results**<br>
> Epi Info's Box protocol is to have a folder caller __EpiInfo and a folder called __EpiInfoPhotos at the All Files root. Create these folders if they do not already exist.<br>
> You should manually create a subfolder of __EpiInfo with the same name as your data collection form. The Epi Info iOS App will write JSON text files to this folder.<br>
> If your data collection form has one or more Image Fields, you should also manually create a subfolder of __EpiInfoPhotos with the same name as your data collection form. The Epi Info iOS App will write image files to this folder.

To use this service, from the main menu screen, touch the three-line icon to open the policies and logs menu screen.

![Form Designer](https://github.com/zfj4/Epi-Info-iOS/blob/master/Box_Phone_0.PNG)<br>

Notice the two buttons, "Connect to Box" and "Disconnect from Box". If there is no current connection, the Connect button will be enabled and the Disconnect button will be disabled. When there is a connection, Connect will be disabled and Disconnect will be enabled.

Touch "Connect to Box".

![Form Designer](https://github.com/zfj4/Epi-Info-iOS/blob/master/Box_Phone_1.PNG)<br>

Enter Box credentials (email address and password) and touch "Authorize" to log in.

![Form Designer](https://github.com/zfj4/Epi-Info-iOS/blob/master/Box_Phone_2.PNG)<br>

Touch "Grant access to Box". This will grant the app on that device access to Box. Access will continue, even upon closing and re-opening the app, until the connection is actively disconnected.

![Form Designer](https://github.com/zfj4/Epi-Info-iOS/blob/master/Box_Phone_3.PNG)<br>

Connect is now disabled and Disconnect is now enabled.

![Form Designer](https://github.com/zfj4/Epi-Info-iOS/blob/master/Box_Phone_4.PNG)<br>

Open a form for data entry. This example will use the Salmonellosis form that is included with Epi Info for Windows.

![Form Designer](https://github.com/zfj4/Epi-Info-iOS/blob/master/Box_Phone_5.PNG)<br>

Upon opening a form, if a Box connection exists, the user is notified that submits, updates, and deletes will also take place on the Box service.

![Form Designer](https://github.com/zfj4/Epi-Info-iOS/blob/master/Box_Phone_6.PNG)<br>

Box actions are recorded in the Activity Log along with local data table actions.

![Form Designer](https://github.com/zfj4/Epi-Info-iOS/blob/master/Box_Phone_7.PNG)<br>

When submitting to Box, the app creates a parent folder called __EpiInfo.

![Form Designer](https://github.com/zfj4/Epi-Info-iOS/blob/master/Box_Web_Browser_0.png)<br>

Within __EpiInfo, the app creates a folder with the same name as the form whose data was sent to Box.

![Form Designer](https://github.com/zfj4/Epi-Info-iOS/blob/master/Box_Web_Browser_1.png)<br>

And within that folder, the app creates a text file for each record. The name of the file is the unique identifier for the record.

![Form Designer](https://github.com/zfj4/Epi-Info-iOS/blob/master/Box_Web_Browser_2.png)<br>

And example of a text file containing a single Salmonellosis record.

![Form Designer](https://github.com/zfj4/Epi-Info-iOS/blob/master/Box_Web_Browser_3.png)<br>

[Home](https://github.com/Epi-Info/Epi-Info-iOS/wiki/)<br>