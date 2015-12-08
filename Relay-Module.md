## Relay Module

The DFRobot Single Relay blocks the number of electronic modules. It can be used in interactive projects. This relay shield uses Omron G5LA high-quality relay. It can also be used to control the lighting, electrical and other equipment`s. The modular design makes it easy to expand with the MCU board (not included). The Relay output state by a light-emitting diode. It can be controlled through the digital IO port, such as solenoid valves, lamps, motors and other high current or high voltage devices.

### Hardware Connection:

![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Digital-Push-Button/RaspberryDigitalButton.png)

### Sample Code:

#### Description:

Push the button and the LED will be turn on.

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
        private const int KEY_PIN = 2;
        private const int Relay = 13;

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
            arduino.pinMode(KEY_PIN, PinMode.INPUT);
            arduino.pinMode(Relay, PinMode.OUTPUT);
            //Set the timer to schedule blink() every one second.
            blinkTimer = new DispatcherTimer();
            blinkTimer.Interval = TimeSpan.FromMilliseconds(50);
            blinkTimer.Tick += blink;
            blinkTimer.Start();
        }

        private void blink(object sender, object e)
        {
            if(arduino.digitalRead(KEY_PIN)==PinState.HIGH)
            {
                arduino.digitalWrite(Relay, PinState.HIGH);
            }
            else
            {
                arduino.digitalWrite(Relay, PinState.LOW);
            }
        }
    }
}


  ```
