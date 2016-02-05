## Joystick Module

Lots of robot projects need joystick. This updated joystick module V2 provides an affordable solution.  Simply connect  to two analog inputs, the robot is at your commands with X,Y control. It also has a switch that is connected to a digital pin.  This joystick module can be easily connect to Arduino by our IO Expansion Shield with supplied cables.


### Hardware Connection:

![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Advanced/Joystick/5.PNG)

### Sample Code:

#### Description:

Display the value from the Joystick module on “Output” monitor.

If the module is motionless,this is the value.

![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Advanced/Joystick/Joystick1.PNG)

If the module is motionless,this is the value.

![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Advanced/Joystick/Joystick.PNG)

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
        private DispatcherTimer textAxisValueTimer;     //Timer for the LED to textAxisValue every one second
        ushort X_Axis_Value = 0;                //Pin number of the on Joystick
        ushort Y_Axis_Value = 0;                //Pin number of the on Joystick
        private const byte key_stick = 2;       //Pin number of the on Joystick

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
            arduino.pinMode(key_stick, PinMode.INPUT);

            //Set the timer to schedule textAxisValue() every one second.
            textAxisValueTimer = new DispatcherTimer();
            textAxisValueTimer.Interval = TimeSpan.FromMilliseconds(50);
            textAxisValueTimer.Tick += textAxisValue;
            textAxisValueTimer.Start();
        }

        private void textAxisValue(object sender, object e)
        {
            X_Axis_Value = arduino.analogRead("A5");
            Y_Axis_Value = arduino.analogRead("A4");

            Debug.WriteLine("X_Axis_Value:");
            Debug.WriteLine(X_Axis_Value);
            Debug.WriteLine("Y_Axis_Value:");
            Debug.WriteLine(Y_Axis_Value);

            if (arduino.digitalRead(key_stick) == PinState.LOW)
            {
                Debug.WriteLine("Key Stute:ON");
            }
            else
            {
                Debug.WriteLine("Key Stute:OFF");
            }
        }
    }
}
  ```
