##Configuring your device

**NO.2.1** [**You can follow the Official Tutorials from Microsoft Azure;** ](https://github.com/Azure/connectthedots/blob/master/Devices/DeviceSetup.md)

**NO.2.2** **You need connect the dots getting started project. For this project, follow the instructions for configuring the following:**

Arduino with water plant system (Click here to view)

If you are following the getting started project, the next task is the sample website deployment.

**NO.2.3.** **To build your project**

2.3.1 [Click here](https://github.com/DFRobot/Windows-10-IoT-text-code/) to download the code and open the project file by Victual Studio 2015.

2.3.2 Before you build the project solution, you need add some existing item. You can view this tutorials to learn how to existing item. You need build this project when you finish add exiting item.

2.3.3 You need change some inform of this project:

2.3.4 If you want to add some new sensor, you should create the code like this picture.

![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Application/Device/2.3.2.1.png)

For example, I create a temperature sensor and call it “sensors_one”. Then I give it a MAC number, name and unit. These information will be showed on the web app.

2.3.5 Then you need create a port to connect the sensor and web app; Follow this code you need to change these information: “serviceBusNamespace”, “keyName”, “key”, “displayName”, “organization”, and “location”. 

![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Application/Device/2.3.2.2.png)

2.3.6 ServiceBusNamespace: choice your service bus which was build, follow this picture, I build two service bus and choice the “DFRexample-ns” for the example code:

![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Application/Device/2.3.2.3..jpg)

2.3.7 KeyName and key: choice the DFRexample-ns service bus and click connection information, you will see Access connection information. There are some connections can be choiced, I choice “D1” for the example code and use it connect my device and web app. You need to copy the key on you code so that Web app can be recognized which data channels are connected.

![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Application/Device/2.3.2.4.png)

2.3.8 DisplayName: This part is displayed the date types which was choiced from the sensor. I choice the temperature sensor for the example.

2.3.9 Organization: Show your organization name or logo name;

2.3.10 Location: Work place solution name;

2.3.11 Then we need to send the date which from the sensor. The next code is send the date. Remember one thing about this: “item.guid ==”2198a348-e2f9-4438-ab23-ab23-82a3930662ac”
These number which use red color to mark must be the same between notion 1 and this code. 

![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Application/Device/2.3.3.png)

You can click to download the code of this project to build your own IoT system. There is other project you can download and view (Click here to view). If you have finish to build this project you can go on the next step publish website deployment.
