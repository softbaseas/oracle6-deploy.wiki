# SoftBASE A/S Oracle 12c Template Guide

## Template

To import the template (sbsv12l6masterv3), the assembly file has to be imported to Oracle VM Manager firstly:

* In Oracle VM Manager, click on "Repositories"
* Select the desired repository
* Select "Assemblies"
<<<<<<< HEAD
* In the menu bar, click "Import VM Assembly" (![Import VM Assembly](template-guide1.png))
=======
* In the menu bar, click "Import VM Assembly" (![Import VM Assembly](/images/template-guide1.png))
>>>>>>> deaecf0ae1486a8a76f85e033aa0188f34b2b335

A message box will pop up. In the text field, type in the URL to the assembly file ("sbsv12l6masterv3.ova"). Then click "OK". The file is about 50 gigabytes, so it will take a while.

When the import is done, click on the assembly, and click "Create VM Template". Select sbsv12l6masterv3, give a name, and click "OK".

This import will take a while again.

When the import of the template is finished, a server can be created from the template:

* Click on "Create Virtual Machine"
* Select "Clone from an existing VM Template"
* Choose the right repository
* Select the correct VM Template
* Give the machine a name
* Select a Server Pool
* Click "Finish"

Now a virtual machine has been created from the template. A few settings has to be done:

* Select the virtual machine just created, and click "Edit"
* Go to the "Networks" tab
* There are 1 VNIC already with MAC Address 00:21:f6:bc:11:db. In the "Action" column, click the red X to remove it
* Now select the correct network for main communication and click "Add VNIC" (this will become eth0)
* Select the correct network for internal server communication and click "Add VNIC" (this will become eth1)
* Under "Boot Order", select Disk, Click "Move selected items to: Boot Order:"
* Click OK

The server can now be booted.
