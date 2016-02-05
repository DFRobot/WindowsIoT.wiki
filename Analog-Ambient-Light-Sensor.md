## Ambient Light Sensor

Here comes DFRobot's new Analog Ambient Light Sensor. Brand new design and much more convenient to use.This module help you to detect the light density and reflect the analog voltage signal back to MCU controller.
We also use the enviromental PT550 light sensor and it is more sensitive to light than normal one. Place check following improvement we made. We always devote to bring better user experience.

### Hardware Connection:

![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Ambient-Light-Sensor/RaspberryAmbientLightSensor.png
)

### Sample Code:

#### Description:

Display the Ambient Light Sensor on “Output” monitor.
![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Ambient-Light-Sensor/1.png
)

The value will be large in the daytime and small at night.

1.When it work at night, the value will be small.

![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Ambient-Light-Sensor/g25641.jpg
)
![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Ambient-Light-Sensor/22.png
)

2.When it work at daytime,the value will be larger

![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Ambient-Light-Sensor/g24907.jpg
)
![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Ambient-Light-Sensor/32.png
)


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
        private DispatcherTimer readAmbientTimer;     //Timer for the LED to readAmbient every one second
        ushort Ambient_light = 0;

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

            //Set the timer to schedule readAmbient() every one second.
            readAmbientTimer = new DispatcherTimer();
            readAmbientTimer.Interval = TimeSpan.FromMilliseconds(20);
            readAmbientTimer.Tick += readAmbient;
            readAmbientTimer.Start();
        }

        private void readAmbient(object sender, object e)
        {
            Ambient_light = arduino.analogRead("A5");

            Debug.WriteLine(Ambient_light);
        }
    }
}
  ```
