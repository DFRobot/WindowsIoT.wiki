## Digital Push Button

This is a big button which gives the first touch of the physical world.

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

  namespace DFRobotWindowsIoTTempelate
  {
      public sealed partial class MainPage : Page
      {
          UsbSerial usb;                          //Handle the USB connction
          RemoteDevice arduino;                   //Handle the arduino
          private DispatcherTimer readButtonTimer;     //Timer for the LED to blink every one second
          private const int LED_PIN = 13;         //Pin number of the on board LED
          private const int BUTTON_PIN = 2;       //Pin number of the push button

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
              //Set the led pin mode as OUTPUT.
              arduino.pinMode(LED_PIN, PinMode.OUTPUT);

              //Set button pin mode as INPUT.
              arduino.pinMode(BUTTON_PIN, PinMode.INPUT);

              //Set the timer to schedule every 20 ms.
              readButtonTimer = new DispatcherTimer();
              readButtonTimer.Interval = TimeSpan.FromMilliseconds(20);
              readButtonTimer.Tick += readButton;
              readButtonTimer.Start();
          }

          private void readButton(object sender, object e)
          {
              if (arduino.digitalRead(BUTTON_PIN) == PinState.HIGH)  //Button is pressed.
              {
                  //Turn on the LED.
                  arduino.digitalWrite(LED_PIN, PinState.HIGH);
              }
              else    //Button is released.
              {
                  //Turn off the LED.
                  arduino.digitalWrite(LED_PIN, PinState.LOW);
              }
          }
      }
  }
  ```
