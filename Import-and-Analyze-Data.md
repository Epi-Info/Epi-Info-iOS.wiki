## Import and Analyze Data

The Epi Info iOS app can import comma-delimited datasets and store them in the device's SQL table. To do this, email a .csv file to an account that can be read with the device's native email app.

![Import and Analyze](https://github.com/zfj4/Epi-Info-iOS/blob/master/IMG_9726.PNG)

Touch and hold, then release the attachment. You will see the option to open the file with Epi Info. Touch the Epi Info icon.

![Import and Analyze](https://github.com/zfj4/Epi-Info-iOS/blob/master/IMG_9727.PNG)

The app will read the file and display the names of the dataset and variables, along with some information about the columns. The dataset name and variable names are editable fields.

![Import and Analyze](https://github.com/zfj4/Epi-Info-iOS/blob/master/IMG_9728.PNG)

At the bottom of the metadata table are "Cancel" and "Save" buttons. Touch "Save". It may take some time to load all of the data into a SQL table so the progress will be displayed at the top of the screen.

![Import and Analyze](https://github.com/zfj4/Epi-Info-iOS/blob/master/IMG_9729.PNG)

If there is a data collection form with the same name and same fields on the device, then the records may be read and edited with the form. Regardless, the table is now available for analysis in the Analyze Data portion of the app.

![Import and Analyze](https://github.com/zfj4/Epi-Info-iOS/blob/master/IMG_9730.PNG)

Touch the "Set Data Source" banner to see the available data sources. For now, only locally-stored SQL datasets are available.

![Import and Analyze](https://github.com/zfj4/Epi-Info-iOS/blob/master/IMG_9731.PNG)

Touch "Table from Device" to see a list of stored datasets. This list will contain datasets loaded from CSV and datasets created with a collection form. The circular red buttons allow deletion of a dataset. (Touching a delete button will prompt the user to confirm before deletion occurs.)

![Import and Analyze](https://github.com/zfj4/Epi-Info-iOS/blob/master/IMG_9732.PNG)

Touching a dataset name will load that dataset into a temporary table for analysis. This can take some time so progress is displayed.

![Import and Analyze](https://github.com/zfj4/Epi-Info-iOS/blob/master/IMG_9733.PNG)

After loading, the dataset name and record count are displayed, and an "Add Analysis" banner appears at the bottom of the screen.

![Import and Analyze](https://github.com/zfj4/Epi-Info-iOS/blob/master/IMG_9734.PNG)

Touching "Add Analysis" reveals the available analyses.

![Import and Analyze](https://github.com/zfj4/Epi-Info-iOS/blob/master/IMG_9735.PNG)

Different analyses require different variables to be specified. Pickers are used to select these variables. On iPad, these Pickers are always displayed. On iPhone, they are hidden until the user touches a button. Here, the user has touched "Select Outcome Variable" in the Tables analysis.

![Import and Analyze](https://github.com/zfj4/Epi-Info-iOS/blob/master/IMG_9736.PNG)

Here, the Outcome and Exposure variables are both set. Touch the gear button to run the analysis and display the results.

![Import and Analyze](https://github.com/zfj4/Epi-Info-iOS/blob/master/IMG_9737.PNG)

Here are the results of this analysis of fictitious foodborne outbreak data. Touch the gear again to select different variables.

![Import and Analyze](https://github.com/zfj4/Epi-Info-iOS/blob/master/IMG_9738.PNG)

Analyze Data also offers a SQL Tool for executing SQL queries and updates on existing data tables.

![Import and Analyze](https://github.com/zfj4/Epi-Info-iOS/blob/master/IMG_9739.PNG)

In addition to the standard SQL language, this tool also offers a small set of additional commands and functions. Touch the question mark button for details.

![Import and Analyze](https://github.com/zfj4/Epi-Info-iOS/blob/master/IMG_9740.PNG)

[Home](https://github.com/Epi-Info/Epi-Info-iOS/wiki/)<br>
[Store and Export Data](https://github.com/Epi-Info/Epi-Info-iOS/wiki/Store-and-Export)<br>
[Import and Analyze Data](https://github.com/Epi-Info/Epi-Info-iOS/wiki/Import-and-Analyze-Data)