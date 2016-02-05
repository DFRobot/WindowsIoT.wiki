## UV Sensor

The ML8511 is a UV sensor, which is suitable for acquiring UV intensity indoors or outdoors. iT is equipped with an internal amplifier, which converts photo-current to voltage depending on the UV intensity. This unique feature offers an easy interface to external circuits such as ADC. In the power down mode, typical standby current is 0.1A, thus enabling a longer battery life.


### Hardware Connection:

![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Advanced/UV_Sensor/8.PNG)

### Sample Code:

#### Description:

Display the value from the UV Sensor on “Output” monitor.

![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Advanced/UV_Sensor/UV_Sensor1.PNG.png)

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
        private DispatcherTimer textUVsensorTimer;     //Timer for the LED to textUVsensor every one second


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

            //Set the timer to schedule textUVsensor() every one second.
            textUVsensorTimer = new DispatcherTimer();
            textUVsensorTimer.Interval = TimeSpan.FromMilliseconds(50);
            textUVsensorTimer.Tick += textUVsensor;
            textUVsensorTimer.Start();
        }


        private void textUVsensor(object sender, object e)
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
