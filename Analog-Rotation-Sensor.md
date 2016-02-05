## Rotation Sensor

This Rotation Sensor can be rotated up to 300-degree. It is based on the potentiometer.It can be very easy to achieve position-dependent interaction with the rotating effect or produce MIDI instrument. So with this sensor you can learn how rotary potentiometer works and what analog signal is. You can have much fun with this basic input device.

### Hardware Connection:

![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Analog-Rotation-Sensor/RaspberryAnalogRotationSensor.png)

### Sample Code:

#### Description:

Rotating the sensor will input different voltage, and change brightness of the onboard LED.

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
        private DispatcherTimer readRotationtime;     //Timer for the LED to readRotation every one second
        ushort Rotation = 0;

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
            arduino.pinMode("A5", PinMode.ANALOG);

            //Set the timer to schedule readRotation() every one second.
            readRotationtime = new DispatcherTimer();
            readRotationtime.Interval = TimeSpan.FromMilliseconds(20);
            readRotationtime.Tick += readRotation;
            readRotationtime.Start();
        }

        private void readRotation(object sender, object e)
        {
            Rotation = arduino.analogRead("A5");

            Debug.WriteLine(Rotation);
        }
    }
}
  ```
