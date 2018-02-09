### Data Collection on iPhone of iPad

To collect data using Epi Info for iOS, first create a data collection form using the latest version of Epi Info for desktop PC.

![Epi Info Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/SalmonellaProject.png)

Right-click on the name of the <b>form</b> (not the project or a page) and select "Save Form as Template".

![Save the Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/SaveFormAsTemplate2.png)

Give the template file a name, typically the same name as the Form.

![Add Template](https://github.com/zfj4/Epi-Info-iOS/blob/master/SalmonellosisTemplate2.png)

Open Windows Explorer. Navigate to the Epi Info install directory and then to the Epi Info 7\Templates\Forms directory.

![XML Template](https://github.com/zfj4/Epi-Info-iOS/blob/master/SalmonellosisXML.png)

Make a copy of the XML template file just created. Change the extension of the file from xml to epiform.

![Epiform Template](https://github.com/zfj4/Epi-Info-iOS/blob/master/SalmonellosisEpiform.png)

Now send the .epiform file to an email address that can be retrieved from the iOS device. Open the message in the device's native email app.

![Email](https://github.com/zfj4/Epi-Info-iOS/blob/master/Email.png)

Touch, hold, and release the attachment and you will see the option to open the file with Epi Info.

![Select Attachment](https://github.com/zfj4/Epi-Info-iOS/blob/master/SelectAttachment.png)

Open the file with Epi Info. The Epi Info app will start and display a screen showing the layout of the form on the device. Scroll to the bottom of the screen and touch "Save". (No data may be entered or saved from this screen. Only the form itself is saved to the device.)

![Form Preview](https://github.com/zfj4/Epi-Info-iOS/blob/master/TopOfFormToImport3.png)

If there is a cloud data source (see [Azure Cloud Data Storage](https://github.com/Epi-Info/Epi-Info-iOS/wiki/Azure-Cloud-Data-Storage)) for this form, then the cloud credentials may be entered on the next screen. Otherwise, simply touch "Save" again. If there is no cloud data source, then all data will be stored on the iPhone or iPad only and may then be exported to a PC for aggregation and analysis.

(Note: If this is a Child Form, place an underscore (_) at the beginning of the form's name. This prevents its being displayed on the list of Main Forms. See [Parent/Child Forms](https://github.com/Epi-Info/Epi-Info-iOS/wiki/Parent-and-Child-Forms).)

![Name the Form](https://github.com/zfj4/Epi-Info-iOS/blob/master/NameTheForm3.png)

[Home](https://github.com/Epi-Info/Epi-Info-iOS/wiki/)<br>
[Store and Export Data](https://github.com/Epi-Info/Epi-Info-iOS/wiki/Store-and-Export)<br>
[Import and Analyze Data](https://github.com/Epi-Info/Epi-Info-iOS/wiki/Import-and-Analyze-Data)