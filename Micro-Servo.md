## Micro Servo

Do you need a servo for a tiny little project? Or are you seeking for an affordable solution? This mini servo is quite impressive, it does quite the job for a large range of tasks. Only weights 9 grams and gives you a 1.6kg cm torque. Pretty strong regarding its size. Suitable for Beam robots and other automation tasks. Keep in mind that if you need some heavy lifting you should be considering some of our other options. This servo is for you if you are planning on building smaller size robots. 

### Hardware Connection:

![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Advanced/Mrcro%20Servo/6.PNG)

### Sample Code:

#### Description:

To sweep the servo is the main function of this sample code,The angle is changed from this figure.

![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Advanced/Mrcro%20Servo/7.PNG)


#### Steps:
1.  [Get Started Tutorial](https://github.com/DFRobot/WindowsIoT/wiki/Get-Started)
1.  Modify the Code in “MainPage.xaml.cs”.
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
        private DispatcherTimer textServoTimer;     //Timer for the LED to textServo every one second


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
            Debug.WriteLine("Device Ready");

            var action = Dispatcher.RunAsync(Windows.UI.Core.CoreDispatcherPriority.Normal, new Windows.UI.Core.DispatchedHandler(() =>
            {
                setup();
            }));
        }

        private void setup()
        {
            arduino.pinMode(3, PinMode.SERVO);
            textServoTimer = new DispatcherTimer();
            textServoTimer.Interval = TimeSpan.FromMilliseconds(500);
            textServoTimer.Tick += textServo;
            textServoTimer.Start();
        }

        private bool flag;

        private void textServo(object sender, object e)
        {
            if (flag)
            {
                arduino.analogWrite(3, 180);
                flag = false;
                Debug.WriteLine("180`");
            }

            else
            {
                flag = true;
                arduino.analogWrite(3, 0);
                Debug.WriteLine("0`");
            }

        }

    }
}
  ```