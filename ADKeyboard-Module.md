## ADKeyboard Module

This keyboard uses an analog input to read the five key state which saves IO resource for the Arduino. It can be used together with our I/O expansion boards to make amazing interactive project. 

### Hardware Connection:

![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Soil moisture Module/RaspberrySoilmoistureModule.png
)

### Sample Code:

#### Description:

Display the value from the Soil Moisture Sensor on “Output” monitor.

![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Soil moisture Module/1.png
)

1.If you put it in the dry soil, the value will be small.

![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Soil moisture Module/11.png
)
![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Soil moisture Module/12.png
)

2.If you put it in the wettest soil, the value will be larger.

![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Soil moisture Module/21.png
)
![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Soil moisture Module/22.png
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
        private DispatcherTimer blinkTimer;     //Timer for the LED to blink every one second
        ushort Keyboard = 0;       //Pin number of the on Keyboard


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
            blinkTimer.Interval = TimeSpan.FromMilliseconds(500);
            blinkTimer.Tick += blink;
            blinkTimer.Start();
        }

        private void blink(object sender, object e)
        {
            Keyboard = arduino.analogRead("A5");

            Debug.WriteLine(Keyboard);
        }
    }
}
  ```
