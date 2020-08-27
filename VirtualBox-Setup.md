### Setting Up VirtualBox for Windows on a Mac

After installing VirtualBox, run the program. I already have a VirtualBox configured for Windows 7, but I will go through the steps for creating another one. Before you begin, you will need a Windows Installer file saved on your Mac somewhere. You're going to create a virtual CD drive and point it to that file. I don't have that file anymore so I can't do the final steps. But I think/hope this will help.

Click the "New" button.

![Form Designer](https://github.com/zfj4/Epi-Info-iOS/blob/master/VirtualBox1.png)<br>

You may need to create a destination folder before doing this step. Make that folder the "Machine Folder" and give the virtual machine a name like "WindowsForEpiInfo". Click "Continue".

![Form Designer](https://github.com/zfj4/Epi-Info-iOS/blob/master/VirtualBox2.png)<br>

State how much memory your virtual machine will have. I'm keeping the default 2048MB for this demo but I use 4096MB for the Machine that I actually use. That is half of the memory that my MacBook has. You probably don't want to use more than half of your Mac's memory. Click "Continue".

![Form Designer](https://github.com/zfj4/Epi-Info-iOS/blob/master/VirtualBox3.png)<br>

Select "Create a virtual hard disk now" and click "Create".

![Form Designer](https://github.com/zfj4/Epi-Info-iOS/blob/master/VirtualBox4.png)<br>

Select "VDI" and click "Continue".

![Form Designer](https://github.com/zfj4/Epi-Info-iOS/blob/master/VirtualBox5.png)<br>

I select "Fixed size" because I don't want it to take all of my Mac's storage. Click "Continue".

![Form Designer](https://github.com/zfj4/Epi-Info-iOS/blob/master/VirtualBox6.png)<br>

Dedicate some storage space to your virtual machine. I've dedicated 100GB of my MacBook's 250GB. I use my virtual machine for developing Epi Info in addition to just running Epi Info. So you might not need quite that much. But I'm pretty sure you will need more than the default 32GB. Just installing Windows probably requires more than 32. Dedicate some space and click "Create".

![Form Designer](https://github.com/zfj4/Epi-Info-iOS/blob/master/VirtualBox7.png)<br>

Now "WindowsForEpiInfo" is on the list of machines. Right-click on it and select "Settings".

![Form Designer](https://github.com/zfj4/Epi-Info-iOS/blob/master/VirtualBox8.png)<br>

![Form Designer](https://github.com/zfj4/Epi-Info-iOS/blob/master/VirtualBox9.png)<br>

Click "Storage" and then click the icon that looks like a floppy disk with a plus sign on it.

![Form Designer](https://github.com/zfj4/Epi-Info-iOS/blob/master/VirtualBox10.png)<br>

Click "Optical Drive".

![Form Designer](https://github.com/zfj4/Epi-Info-iOS/blob/master/VirtualBox11.png)<br>

Click the "Add" button.

![Form Designer](https://github.com/zfj4/Epi-Info-iOS/blob/master/VirtualBox12.png)<br>

Here is where you tell it where you saved the Windows Installer file. Then, if I remember correctly, you can start the machine and it will boot from the virtual CD drive that you just created and install Windows. After that, you can remove the optical drive and when you boot the machine, it will be like turning on a Windows PC.

![Form Designer](https://github.com/zfj4/Epi-Info-iOS/blob/master/VirtualBox13.png)<br>
