##Configuring your device

**NO.2.1** [**You can follow the Official Tutorials from Microsoft Azure;** ](https://github.com/Azure/connectthedots/blob/master/Devices/DeviceSetup.md)

**NO.2.2** **You need connect the dots getting started project. For this project, follow the instructions for configuring the following:**

Arduino with water plant system (Click here to view)

If you are following the getting started project, the next task is the sample website deployment.

**NO.2.3.** **To build your project**

2.3.1 [Click here](https://github.com/DFRobot/Windows-10-IoT-text-code/) to download the code and open the project file by Victual Studio 2015.

![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Application/Device/NO1.1.1.png)

2.3.2 You need chance some information from this project. Follow the next steps to modificate function.

2.3.2.1 Open the project from step 2.3.1, and find this code as shown in the figure. To add a new sensor, you need create the new "List" function and give it "Name", "MAC number", "feature Name" and "tab",Get the information from the figure:

**Name:**sensor_one;

**MAC number:**2198a348-e2f9-4438-ab23-82a3930662ac;

**Feature Name:**Temperature;

**tab:**F;

![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Application/Device/2.3.2.1.png)

2.3.2.2 Then create a port to connect the sensor and web app. To make sure it can be connected between the device and web app. you should modify the key from the figure.

![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Application/Device/2.3.2.2.png)

2.3.2.3 To find the key, you should open "ServiveBus" from the Microsoft Azure as shown in this figure.Chioce one bus in Nameplace which you need to be connected. Click the "EVENT HUBS", there are two connections at the form. Choice "ehdivice" and click the "CONNECTION INFORMATION" to see the key. ([click here](https://manage.windowsazure.com/@dfrobotChinahotmail.onmicrosoft.com#Workspaces/ServiceBusExtension/namespaces) to visit the Internet)

![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Application/Device/NO1.3.png)

2.3.2.4 you should copy the code in the project. and copy the key number to the function.

![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Application/Device/2.3.2.4.png)

2.3.3 the final function is to be send the date to the web app. Give the value to the sensor1.value.

![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Application/Device/2+.3.3.png)

You can view the next step [Plublish the Web](https://github.com/DFRobot/WindowsIoT/wiki/Publishing-Website-deployment) when you finish this step.

