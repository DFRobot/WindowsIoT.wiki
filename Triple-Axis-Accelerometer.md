## Triple Axis Accelerometer

3-Axis acceleration sensor is an electronic equipment which could measure the acceleration during the object motion. It could help you to analyse the target motion position or direction. The typical interactive application could be the posture recognition and action recognition, such as WII game applications. These video game device are all using internal acceleration sensor, calculate the current motion direction by conversion algorithm. And most of the recent smart device are based the same theory, like Misfit, Microsoft band .etc.

### Hardware Connection:

![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Advanced/Triple%20Axis%20Accelerometer/Triple%20Axis.png)

### Sample Code:

#### Description:

Display the value from the Triple Axis Accelerometer Sensor on “Output” monitor.

![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Advanced/Triple%20Axis%20Accelerometer/Triple%20Axis%20Accelerometer.PNG)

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
        UsbSerial usb;                               //Handle the USB connction
        RemoteDevice arduino;                        //Handle the arduino
        private DispatcherTimer textAccelerometerTimer;          //Timer for the LED to textAccelerometer every one second
        int Value_X = 0, Value_Y = 0, Value_Z = 0;   //define the three kind of value of the sensor
        bool time10_flag = false;                    //flag the status of count times 
        byte time10_count = 0;                       //To record the accelerometer times  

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
            arduino.pinMode("A5", PinMode.ANALOG);
            arduino.pinMode("A4", PinMode.ANALOG);
            arduino.pinMode("A3", PinMode.ANALOG);

            //Set the timer to schedule textAccelerometer() every one second.
            textAccelerometerTimer = new DispatcherTimer();
            textAccelerometerTimer.Interval = TimeSpan.FromMilliseconds(50);
            textAccelerometerTimer.Tick += textAccelerometer;
            textAccelerometerTimer.Start();
        }


        private void textAccelerometer(object sender, object e)
        {
            Getdata();
            if (time10_flag)
            {
                Value_X = Value_X / 10;
                Value_Y = Value_Y / 10;
                Value_Z = Value_Z / 10;

                Debug.WriteLine("Value_X:");
                Debug.WriteLine(Value_X);
                Debug.WriteLine("Value_Y:");
                Debug.WriteLine(Value_Y);
                Debug.WriteLine("Value_Z:");
                Debug.WriteLine(Value_Z);

                time10_flag = false;
            }


        }

        private void Getdata()
        {
            Value_X += arduino.analogRead("A3");
            Value_Y += arduino.analogRead("A4");
            Value_Z += arduino.analogRead("A5");
            time10_count++;
            if (time10_count == 10)
            {
                time10_flag = true;
                time10_count = 0;
            }
        }
    }
}
  ```