## Soil moisture Module

The new soil moisture sensor uses Immersion Gold which protects the nickel from oxidation. Electroless nickel immersion gold (ENIG)  has several advantages over more conventional (and cheaper) surface platings such as HASL (solder), including excellent surface planarity (particularly helpful for PCB's with large BGA packages), good oxidation resistance, and usability for untreated contact surfaces such as membrane switches and contact points.

### Hardware Connection:

![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Soil%20moisture%20Module/RaspberrySoilmoistureModule.png
)

### Sample Code:

#### Description:

Display the value from the Soil Moisture Sensor on “Output” monitor.

![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Soil%20moisture%20Module/1.png
)

1.If you put it in the dry soil, the value will be small.

![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Soil%20moisture%20Module/11.png
)
![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Soil%20moisture%20Module/12.png
)

2.If you put it in the wettest soil, the value will be larger.

![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Soil%20moisture%20Module/21.png
)
![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Soil%20moisture%20Module/22.png
)


#### Steps:
1.  [Get Started Tutorial](https://github.com/DFRobot/WindowsIoT/wiki/Get-Started)
1.  Modify the Code in “MainPage.xaml.cs”.
  ![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Get-Started/image11.jpeg)

  ```C#
using Windows.UI.Xaml;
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
        private DispatcherTimer textMoistureTimer;     //Timer for the LED to textMoisture every one second
                                                //PinState Last_Key_Value = 0;
        ushort Moisture = 0;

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
            //Set the timer to schedule textMoisture() every one second.
            textMoistureTimer = new DispatcherTimer();
            textMoistureTimer.Interval = TimeSpan.FromMilliseconds(10);
            textMoistureTimer.Tick += textMoisture;
            textMoistureTimer.Start();
        }

        private void textMoisture(object sender, object e)
        {
            Moisture = arduino.analogRead("A5");

            Debug.WriteLine(Moisture);
        }
    }
}

  ```