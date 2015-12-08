## Soil moisture Module

The new soil moisture sensor uses Immersion Gold which protects the nickel from oxidation. Electroless nickel immersion gold (ENIG)  has several advantages over more conventional (and cheaper) surface platings such as HASL (solder), including excellent surface planarity (particularly helpful for PCB's with large BGA packages), good oxidation resistance, and usability for untreated contact surfaces such as membrane switches and contact points.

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
  /*
    # Description:
    # When you push the digital button, the Led 13 on the board will turn on. Otherwise,the led turns off.
  */

  using Windows.UI.Xaml;
using Windows.UI.Xaml;
using Windows.UI.Xaml.Controls;
using Microsoft.Maker.RemoteWiring;
using Microsoft.Maker.Serial;
using System;
using System.Diagnostics;

namespace DFrobotWindowIOTTempelate
{
    public sealed partial class MainPage : Page
    {
        UsbSerial usb;                          //Handle the USB connction
        RemoteDevice arduino;                   //Handle the arduino
        private DispatcherTimer blinkTimer;     //Timer for the LED to blink every one second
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
            arduino.pinMode("A5", PinMode.INPUT);
            //Set the timer to schedule blink() every one second.
            blinkTimer = new DispatcherTimer();
            blinkTimer.Interval = TimeSpan.FromMilliseconds(10);
            blinkTimer.Tick += blink;
            blinkTimer.Start();
        }

        private void blink(object sender, object e)
        {
            Moisture = arduino.analogRead("A5");
            
            Debug.WriteLine(Moisture);
        }
    }
}


  ```
