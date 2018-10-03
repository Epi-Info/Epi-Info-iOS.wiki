**Using Forms with Image Fields**<br>

The Epi Info app can use the iOS device's camera to capture an image. This image is not stored to the device's Camera Roll, but to a directory associated with the Epi Info form. To use this feature, first include an Image Field when designing the form in Epi Info for Windows.

After opening the form on the iOS device, touch the field's image to activate the camera. (The field uses the Epi Info icon as a placeholder image prior to capturing an image with the camera.)

Capture an image and touch "Use Photo" to save an image file that is associated with the image field.<br>

![Image Fields](https://github.com/zfj4/Epi-Info-iOS/blob/master/Image_Field_0.PNG)

To package the data, including images, use the same steps described in [Store and Export Data](https://github.com/Epi-Info/Epi-Info-iOS/wiki/Store-and-Export). Notice that in addition to the sync file, the email also has image files attached.<br>

![Image Fields](https://github.com/zfj4/Epi-Info-iOS/blob/master/Image_Field_1.PNG)

Epi Info for Windows stores images as bitmaps in a database table. The import process looks for image files in a subdirectory of the sync file's location that contains "EpiInfo". So we recommend creating a folder called "EpiInfo" in the directory where Epi Info 7 is saved.<br>

![Image Fields](https://github.com/zfj4/Epi-Info-iOS/blob/master/Image_Field_2.PNG)

And saving the sync file and all image files together in a sub-folder of this EpiInfo folder.<br>

![Image Fields](https://github.com/zfj4/Epi-Info-iOS/blob/master/Image_Field_3.PNG)

Follow the import process using the sync file in this folder.<br>

![Image Fields](https://github.com/zfj4/Epi-Info-iOS/blob/master/Image_Field_4.PNG)

The record, including the image, has been successfully imported.<br>

![Image Fields](https://github.com/zfj4/Epi-Info-iOS/blob/master/Image_Field_5.PNG)

[Home](https://github.com/Epi-Info/Epi-Info-iOS/wiki/)<br>