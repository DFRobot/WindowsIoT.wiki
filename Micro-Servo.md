## Micro Servo

Do you need a servo for a tiny little project? Or are you seeking for an affordable solution? This mini servo is quite impressive, it does quite the job for a large range of tasks. Only weights 9 grams and gives you a 1.6kg cm torque. Pretty strong regarding its size. Suitable for Beam robots and other automation tasks. Keep in mind that if you need some heavy lifting you should be considering some of our other options. This servo is for you if you are planning on building smaller size robots. 

### Hardware Connection:

![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Digital-Push-Button/RaspberryDigitalButton.png)

### Sample Code:

#### Description:

Push the button and the onboard LED will be turn on.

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
        private const int LED_PIN = 13;         //Pin number of the on board LED
        private const byte PIR_sensor = 3;       //Pin number of the on PIR(Motion) Sensor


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
            arduino.pinMode(LED_PIN, PinMode.OUTPUT);
            arduino.pinMode(PIR_sensor, PinMode.INPUT);

            //Set the timer to schedule blink() every one second.
            blinkTimer = new DispatcherTimer();
            blinkTimer.Interval = TimeSpan.FromMilliseconds(500);
            blinkTimer.Tick += blink;
            blinkTimer.Start();
        }

        private void blink(object sender, object e)
        {
            if (arduino.digitalRead(PIR_sensor) == PinState.HIGH)  //LED state is HIGH.
            {
                //Turn off the LED.
                arduino.digitalWrite(LED_PIN, PinState.HIGH);
                //Show the message in the Output dialog.
                Debug.WriteLine("ON");
                //Set local LED state to Low.
            }
            else    //LED state is LOW.
            {
                //Turn on the LED.
                arduino.digitalWrite(LED_PIN, PinState.LOW);
                //Show the message in the Output dialog.
                Debug.WriteLine("OFF");
            }
        }
    }
}
  ```
