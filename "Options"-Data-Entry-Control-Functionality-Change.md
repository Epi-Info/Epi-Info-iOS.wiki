## Change to Options Control Functionality from 2.0.4 to 3.0

In versions 2.0.4 and earlier, Options fields do not offer a blank or empty choice. Upon opening the form or starting a new record, the first choice on the list is (or appears to be) selected:

![2.0.4 Options Cield](https://github.com/zfj4/Epi-Info-iOS/blob/master/FixOptions1.jpg)

However, the value is not actually selected until the user interacts with the Picker. Unless the user moves the Picker away from (and then perhaps back to) the first item, a NULL value will be stored in the database upon saving the record.

In versions 3.0 and later, Options fields **do** offer a blank choice. And a NULL database value will correspond to the blank Options item. So in this example, passively selecting "Left" in 2.0.4 will result in _blank_ being selected in 3.0:

![2.0.4 Options Cield](https://github.com/zfj4/Epi-Info-iOS/blob/master/FixOptions2.jpg)

This may be clearly seen by using the SQL Query and Update tool, which was added in version 3.0. (See the [Import and Analyze Data](https://github.com/Epi-Info/Epi-Info-iOS/wiki/Import-and-Analyze-Data#SQL) tutorial for SQL instructions.) Notice that there are two records with NULL values and no record with a value of 0 (the value for the first choice in an Options field):

![2.0.4 Options Cield](https://github.com/zfj4/Epi-Info-iOS/blob/master/FixOptions3.PNG)

We can use the SQL Query and Update tool to address this issue by setting the column equal to 0 wherever it is NULL:

![2.0.4 Options Cield](https://github.com/zfj4/Epi-Info-iOS/blob/master/FixOptions4.PNG)

After submitting this update, another query will confirm that the changes have been made:

![2.0.4 Options Cield](https://github.com/zfj4/Epi-Info-iOS/blob/master/FixOptions5.PNG)

[Home](https://github.com/Epi-Info/Epi-Info-iOS/wiki/)<br>