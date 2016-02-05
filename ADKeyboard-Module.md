## ADKeyboard Module

This keyboard uses an analog input to read the five key state which saves IO resource for the Arduino. It can be used together with our I/O expansion boards to make amazing interactive project. 

### Hardware Connection:

![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Advanced/keyboard/2.PNG)

### Sample Code:

#### Description:

Each bytton corresponds to a single unique value.Like this picture.
![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Advanced/keyboard/keyboard.PNG)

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
        private DispatcherTimer textKeyboardTimer;     //Timer for the LED to textKeyboard every one second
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
            arduino.pinMode("A5", PinMode.ANALOG);

            //Set the timer to schedule textKeyboard() every one second.
            textKeyboardTimer = new DispatcherTimer();
            textKeyboardTimer.Interval = TimeSpan.FromMilliseconds(500);
            textKeyboardTimer.Tick += textKeyboard;
            textKeyboardTimer.Start();
        }

        private void textKeyboard(object sender, object e)
        {
            Keyboard = arduino.analogRead("A5");

            switch(Keyboard)
            {
                case 901: Debug.WriteLine("S1 OK");
                    break;
                case 725: Debug.WriteLine("S2 OK");
                    break;
                case 669: Debug.WriteLine("S3 OK");
                    break;
                case 799: Debug.WriteLine("S4 OK");
                    break;
                case 613: Debug.WriteLine("S5 OK");
                    break;
                default: Debug.WriteLine("None");
                    break;
            }            
        }
    }
}
  ```
