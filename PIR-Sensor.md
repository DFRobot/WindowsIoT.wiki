## PIR Sensor

PIR sensors allow you to sense motion, almost always used to detect whether a human has moved in or out of the sensors range. They are small, inexpensive, low-power, easy to use and don't wear out. For that reason they are commonly found in appliances and gadgets used in homes or businesses. They are often referred to as PIR, "Passive Infrared", "Pyroelectric", or "IR motion" sensors.


### Hardware Connection:

![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Advanced/PIR_sensor/PIR_Sensor.png)

### Sample Code:

#### Description:

If something are active,the LED of sensor is opened.

![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Advanced/PIR_sensor/actice.png)

we can see the state of the sensor from the Debug.

![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Advanced/PIR_sensor/PIR_sensor_ON.PNG)

If something are motionless,the LED of sensor is closed.

![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Advanced/PIR_sensor/motionless.png)

we can see the state of the sensor from the Debug.

![](https://github.com/DFRobot/WindowsIoT/raw/master/Resource/Image/Advanced/PIR_sensor/PIR_sensor_OFF.PNG)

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
        private DispatcherTimer textPIRsensorTimer;     //Timer for the LED to textPIRsensor every one second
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

            //Set the timer to schedule textPIRsensor() every one second.
            textPIRsensorTimer = new DispatcherTimer();
            textPIRsensorTimer.Interval = TimeSpan.FromMilliseconds(500);
            textPIRsensorTimer.Tick += textPIRsensor;
            textPIRsensorTimer.Start();
        }

        private void textPIRsensor(object sender, object e)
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
