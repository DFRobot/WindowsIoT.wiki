## Get Started with DFRobot Windows 10 IoT Starter Kit

In this tutorial, you can get stared with the windows 10 IoT through the Basic Demo, blinking the onboard LED.

### Hardware List:

* Included in DFRobot Windows 10 IoT Starter Kit
  *  Raspberry Pi 2
  *  Arduino Expansion Shield for Raspberry Pi B+
  *  Micro USB Cable
  *  Power Adapter 5V@2A
  *  Ethernet Cable
  *  Micro SD Memory Card 16GB Class10 with windows 10 IoT included
*  USB Keyboard
*  USB Mouse
*  HDMI Cable
*  Micro USB Cable for Power Supply

### Set up your PC

1.  Make sure you are running Windows 10 (version 10.0.10240) or better.
1.  [Download Visual Studio 2015 Here](https://www.visualstudio.com/downloads/download-visual-studio-vs)

  ![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Get-Started/image2.jpeg)
1.  Install It, remember to select the “Universal Windows App Development Tools”:

  ![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Get-Started/image3.jpeg)
1.  Enable developer mode on your windows 10

  ![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Get-Started/image4.jpeg)
  ![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Get-Started/image5.jpeg)

  ![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Get-Started/image6.jpeg)


### Hardware Connection:

![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Get-Started/image1.jpeg)

1.  Plug the “Arduino Expansion Shield for Raspberry Pi B+” onto the Raspberry Pi 2

1.  Connect Ethernet, mouse, keyboard, HDMI.

1.  Connect Two boards via USB.

1.  Insert the Micro SD card into Raspberry Pi.

1.  Connect USB Power Supply.

1.  After windows 10 IOT is successfully booted. Some basic device information is there and you can use your mouse to control it.

### Set up the Raspberry Pi

1.[Download a Windows 10 IoT Core image here:](http://ms-iot.github.io/content/en-US/Downloads.htm)  
![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Get-Started-Full/image10.png)

2.Install Windows_10_IoT_Core_RPi2.msi  
![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Get-Started-Full/image11.png)

3.Browse into “C:\Program Files (x86)\Microsoft IoT”  
![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Get-Started-Full/image12.png)

4.Insert the micro SD card and select the image file: “C:\Program Files (x86)\Microsoft IoT\FFU\RaspberryPi2\flash.ffu”  
![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Get-Started-Full/image13.png)

5.Safely remove your USB SD card reader.  
**Failing to do this can cause corruption of the image.**  
![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Get-Started-Full/image14.png)

6.Insert your Micro SD card to Raspberry Pi. And connect power supply.  
The windows 10 IOT is successfully booted. Some basic device information is here and you can use your mouse to control it.  
![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Get-Started-Full/image15.png)

### Set up the Arduino:
1.Connect the Raspberry Pi Shield to the PC.

2.Open Arduino. And select the “StandardFirmata”  
![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Get-Started-Full/image16.png)

3.Select “Arduino Leonardo”  
![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Get-Started-Full/image17.png)

4.Select the proper COM port:  
![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Get-Started-Full/image18.png)

5.Upload the sketch  
![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Get-Started-Full/image19.png)

6.Upload Down  
![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Get-Started-Full/image20.png)


### Blink Demo:
1.  [Download the “DFRobotWindowsIoTTempelate” ](https://github.com/DFRobot/DFRobotWindowsIoTTempelate)
1.  Open DFRobotWindowsIoTTempelate Project in the DFRobotWindowsIoTTempelate folder.

  ![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Get-Started/image7.jpeg)
1.  Change the Target to ARM:

  ![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Get-Started/image8.jpeg)
1.  Change the target device to Remote Machine:

  ![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Get-Started/image9.jpeg)
1.  Select your raspberry Pi on the network

  ![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Get-Started/image10.jpeg)
1.  Click the starting debug (or F5) button to compile and upload the Application

  ![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Get-Started/image13.jpeg)
1.  The onboard LED start to blink. Congratulations!!

  ![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Get-Started/image12.jpeg)

### Sample Code:

Main Code is in “MainPage.xaml.cs”. You will modify it in the following tutorial.

  ![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Get-Started/image11.jpeg)

  ```C#
  using Windows.UI.Xaml;
  using Windows.UI.Xaml.Controls;
  using Microsoft.Maker.RemoteWiring;
  using Microsoft.Maker.Serial;
  using System;
  using System.Diagnostics;

  namespace DFRobotWindowsIoTTempelate
  {
      public sealed partial class MainPage : Page
      {
          UsbSerial usb;                          //Handle the USB connction
          RemoteDevice arduino;                   //Handle the arduino
          private DispatcherTimer blinkTimer;     //Timer for the LED to blink every one second
          private const int LED_PIN = 13;         //Pin number of the on board LED
          private PinState ledState;              //Pin state of the LED

          public MainPage()
          {
              this.InitializeComponent();

              //USB VID and PID of the "Arduino Expansion Shield for Raspberry Pi B+"
              usb = new UsbSerial("VID_2341", "PID_8036");

              //Arduino RemoteDevice Constractor via USB.
              arduino = new RemoteDevice(usb);
              //Add DeviceReady callback when connecting successfully
              arduino.DeviceReady += onDeviceReady;

              //Baudrate on 57600 and SerialConfig.8N1 is the default config for Arduino devices over USB
              usb.begin(57600, SerialConfig.SERIAL_8N1);
          }

          private void onDeviceReady()
          {
              //After device is ready this function will be evoked.

              //Debug message "Device Ready" will be shown in the "Output" dialog.
              Debug.WriteLine("Device Ready");
              var action = Dispatcher.RunAsync(Windows.UI.Core.CoreDispatcherPriority.Normal, new Windows.UI.Core.DispatchedHandler(() =>
              {
                  setup();
              }));
          }

          private void setup()
          {
              //Set the initial state of the led.
              ledState = PinState.LOW;

              //Set the pin mode of the led.
              arduino.pinMode(LED_PIN, PinMode.OUTPUT);

              //Set the timer to schedule blink() every one second.
              blinkTimer = new DispatcherTimer();
              blinkTimer.Interval = TimeSpan.FromMilliseconds(1000);
              blinkTimer.Tick += blink;
              blinkTimer.Start();
          }

          private void blink(object sender, object e)
          {
              if (ledState == PinState.HIGH)  //LED state is HIGH.
              {
                  //Turn off the LED.
                  arduino.digitalWrite(LED_PIN, PinState.LOW);
                  //Show the message in the Output dialog.
                  Debug.WriteLine("OFF");
                  //Set local LED state to Low.
                  ledState = PinState.LOW;
              }
              else    //LED state is LOW.
              {
                  //Turn on the LED.
                  arduino.digitalWrite(LED_PIN, PinState.HIGH);
                  //Show the message in the Output dialog.
                  Debug.WriteLine("ON");
                  //Set local LED state to Low.
                  ledState = PinState.HIGH;
              }
          }
      }
  }
  ```
