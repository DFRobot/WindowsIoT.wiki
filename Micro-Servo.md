## Micro Servo

Do you need a servo for a tiny little project? Or are you seeking for an affordable solution? This mini servo is quite impressive, it does quite the job for a large range of tasks. Only weights 9 grams and gives you a 1.6kg cm torque. Pretty strong regarding its size. Suitable for Beam robots and other automation tasks. Keep in mind that if you need some heavy lifting you should be considering some of our other options. This servo is for you if you are planning on building smaller size robots. 

### Hardware Connection:

![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Advanced/Mrcro Servo/6.PNG)

### Sample Code:

#### Description:

********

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
        private DispatcherTimer blinkTimer;     //Timer for the LED to blink every one second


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
            //Set the pin mode of the led.
            arduino.pinMode("A5", PinMode.INPUT);

            //Set the timer to schedule blink() every one second.
            blinkTimer = new DispatcherTimer();
            blinkTimer.Interval = TimeSpan.FromMilliseconds(50);
            blinkTimer.Tick += blink;
            blinkTimer.Start();
        }


        private void blink(object sender, object e)
        {
            int uvLevel = AverageAnalogRead();

            double OutputVoltage = uvLevel / 1024 * 5.0;

            double uvIntensity = mapfloat(OutputVoltage, 0.99, 2.9, 0.0, 15.0);
            if (uvIntensity <= 0) uvIntensity = 0;

            Debug.WriteLine("UV_Sensor_Value:");
            Debug.WriteLine(uvLevel);

            Debug.WriteLine("OutputVoltage:");
            Debug.WriteLine(OutputVoltage);

            Debug.WriteLine("uvIntensity:");
            Debug.WriteLine(uvIntensity);


        }

        private int AverageAnalogRead()
        {
            byte numberofReadings = 8;
            int runningValue = 0;
            for (int x = 0; x < numberofReadings; x++)
            {
                runningValue += arduino.analogRead("A5");
                runningValue /= numberofReadings;
            }
            return (runningValue);
        }

        private double mapfloat(double x, double in_min, double in_max, double out_min, double out_max)
        {
            return (x - in_min) * (out_max - out_min) / (in_max - in_min) + out_min;
        }
    }
}
  ```
