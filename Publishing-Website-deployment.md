##Publishing Website deployment

This document explains how to build and deploy a sample website that is used to show data and alerts in the Connect the Dots project. It assumes you have all necessary software and subscriptions and that you have cloned or download the ConnectTheDots.io project on your machine.

In order for the website publishing to work, you must have run the AzurePrep program discussed in the getting started project, as it creates the event hubs from which the website pulls data, as well as populates the “web.config” file that is published for the Azure website.

If you have the web.config file from AzurePrep, all you need to do is add it to the Website project.

NO.3.1. Open the ConnectTheDots\Azure\WebSite\ConnectTheDotsWebSite.sln solution in Visual Studio and Make sure the web.config file has been updated.

![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Application/Publish/NO.3.1..png)

NO.3.2. First you need to build this project

![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Application/Publish/NO.3.2..png)

NO.3.3. Next right-click on the project name and select Publish

![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Application/Publish/NO.3.3..png)

NO.3.4. Select “Microsoft Azure Web Apps” and hit next.

![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Application/Publish/NO.3.4..jpg)

NO.3.5. It need you to reenter your credentials and hit new to get new Web Apps.

![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Application/Publish/NO.3.5..jpg)

NO.3.6. It also need your Microsoft account to sign in.

![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Application/Publish/NO.3.6..png)

NO.3.7. Select Azure Web Sites, create new one, then hit create to publish
Site name: [pick something unique]
Region: [pick same region as you used for Stream Analytics]
Database server: no database
Database password: [leave suggested password]

![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Application/Publish/NO.3.7..png)

NO.3.8. Websockets setting, Enable Websockets for the new Azure Web site
Browse to https://manage.windowsazure.com and select your Azure Web Site. 

![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Application/Publish/NO.3.8..png)

NO.3.9. Click on the Configure tab. Then set Websockets to On and Click "Save";

![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Application/Publish/NO.3.9..png)

NO.3.10. If you want open the web app to check the date, you can open the web apps from the Microsoft Azure. Then chioce the web app which connect your device and click browse, and it will be shown in a new tab.

![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Application/Publish/NO.1.3.png)

NO.3.11. Open the site in a browser to verify it has deployed correctly. At the bottom of the page you should see “Connected.”. If you see “ERROR undefined” you likely didn’t enable WebSockets for the Azure Web Site (see above section).

![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Application/Publish/NO.3.10..png)

NO.3.12. If you publish the web app successful and make sure the device really to be worked, you will get this form like this picture.

![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Application/Publish/NO.3.11..png)

