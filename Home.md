##Window IOT Beginner Kit

###Hardware List:

* Raspberry Pi Module B
* Arduino Expansion Shield for Raspberry Pi B+
* Magnet Micro USB Cable
* CAT 5 Ethernet Cable
* HDMI Cable
* Micro SD Memory Card 16GB Class10
* USB Keyboard
* USB Mouse

###Hardware Connection:  
![](https://github.com/DFRobot/Win10IOT/raw/master/Window%2010%20IOT%20Beginner%20Kit/image1.png)


###Tutorial:
1.Make sure you are running Windows 10 (version 10.0.10240) or better. Typing “winver” to check the Version.  
![](https://github.com/DFRobot/Win10IOT/raw/master/Window%2010%20IOT%20Beginner%20Kit/image2.png)

2.[Download Visual Studio 2015 Here:](https://www.visualstudio.com/downloads/download-visual-studio)  
![](https://github.com/DFRobot/Win10IOT/raw/master/Window%2010%20IOT%20Beginner%20Kit/image3.png)

3.Install It, remember to select the “Universal Windows App Development Tools”:  
![](https://github.com/DFRobot/Win10IOT/raw/master/Window%2010%20IOT%20Beginner%20Kit/image4.png)

4.Install Windows IoT Core Project Templates  
![](https://github.com/DFRobot/Win10IOT/raw/master/Window%2010%20IOT%20Beginner%20Kit/image5.png)
![](https://github.com/DFRobot/Win10IOT/raw/master/Window%2010%20IOT%20Beginner%20Kit/image6.png)

5.Enable developer mode  
![](https://github.com/DFRobot/Win10IOT/raw/master/Window%2010%20IOT%20Beginner%20Kit/image7.png)
![](https://github.com/DFRobot/Win10IOT/raw/master/Window%2010%20IOT%20Beginner%20Kit/image8.png)
![](https://github.com/DFRobot/Win10IOT/raw/master/Window%2010%20IOT%20Beginner%20Kit/image9.png)

###Set up the Raspberry Pi

1.[Download a Windows 10 IoT Core image here:](http://ms-iot.github.io/content/en-US/Downloads.htm)  
![](https://github.com/DFRobot/Win10IOT/raw/master/Window%2010%20IOT%20Beginner%20Kit/image10.png)

2.Install Windows_10_IoT_Core_RPi2.msi  
![](https://github.com/DFRobot/Win10IOT/raw/master/Window%2010%20IOT%20Beginner%20Kit/image11.png)

3.Browse into “C:\Program Files (x86)\Microsoft IoT”  
![](https://github.com/DFRobot/Win10IOT/raw/master/Window%2010%20IOT%20Beginner%20Kit/image12.png)

4.Insert the micro SD card and select the image file: “C:\Program Files (x86)\Microsoft IoT\FFU\RaspberryPi2\flash.ffu”  
![](https://github.com/DFRobot/Win10IOT/raw/master/Window%2010%20IOT%20Beginner%20Kit/image13.png)

5.Safely remove your USB SD card reader.  
**Failing to do this can cause corruption of the image.**  
![](https://github.com/DFRobot/Win10IOT/raw/master/Window%2010%20IOT%20Beginner%20Kit/image14.png)

6.Insert your Micro SD card to Raspberry Pi. And connect power supply.  
The windows 10 IOT is successfully booted. Some basic device information is here and you can use your mouse to control it.  
![](https://github.com/DFRobot/Win10IOT/raw/master/Window%2010%20IOT%20Beginner%20Kit/image15.png)

###Set up the Arduino:
1.Connect the Raspberry Pi Shield to the PC.

2.Open Arduino. And select the “StandardFirmata”  
![](https://github.com/DFRobot/Win10IOT/raw/master/Window%2010%20IOT%20Beginner%20Kit/image16.png)

3.Select “Arduino Leonardo”  
![](https://github.com/DFRobot/Win10IOT/raw/master/Window%2010%20IOT%20Beginner%20Kit/image17.png)

4.Select the proper COM port:  
![](https://github.com/DFRobot/Win10IOT/raw/master/Window%2010%20IOT%20Beginner%20Kit/image18.png)

5.Upload the sketch  
![](https://github.com/DFRobot/Win10IOT/raw/master/Window%2010%20IOT%20Beginner%20Kit/image19.png)

6.Upload Down  
![](https://github.com/DFRobot/Win10IOT/raw/master/Window%2010%20IOT%20Beginner%20Kit/image20.png)

###Blink your board:
1.Open Visual Studio 2015 and create a new APP:  
![](https://github.com/DFRobot/Win10IOT/raw/master/Window%2010%20IOT%20Beginner%20Kit/image21.png)
![](https://github.com/DFRobot/Win10IOT/raw/master/Window%2010%20IOT%20Beginner%20Kit/image22.png)
![](https://github.com/DFRobot/Win10IOT/raw/master/Window%2010%20IOT%20Beginner%20Kit/image23.png)

2.[Download the dependent library:](https://github.com/ms-iot/remote-wiring)  

3.Decompress the zip file:  
![](https://github.com/DFRobot/Win10IOT/raw/master/Window%2010%20IOT%20Beginner%20Kit/image24.png)

4.Add the reference library:  
![](https://github.com/DFRobot/Win10IOT/raw/master/Window%2010%20IOT%20Beginner%20Kit/image25.png)
![](https://github.com/DFRobot/Win10IOT/raw/master/Window%2010%20IOT%20Beginner%20Kit/image26.png)
![](https://github.com/DFRobot/Win10IOT/raw/master/Window%2010%20IOT%20Beginner%20Kit/image27.png)
![](https://github.com/DFRobot/Win10IOT/raw/master/Window%2010%20IOT%20Beginner%20Kit/image28.png)
![](https://github.com/DFRobot/Win10IOT/raw/master/Window%2010%20IOT%20Beginner%20Kit/image29.png)

5.Add reference:  
![](https://github.com/DFRobot/Win10IOT/raw/master/Window%2010%20IOT%20Beginner%20Kit/image30.png)
![](https://github.com/DFRobot/Win10IOT/raw/master/Window%2010%20IOT%20Beginner%20Kit/image31.png)

6.Enabling USB Capabilities  
![](https://github.com/DFRobot/Win10IOT/raw/master/Window%2010%20IOT%20Beginner%20Kit/image32.png)

7.Add following code here:  

```
    <DeviceCapability Name="serialcommunication">
      <Device Id="any">
        <Function Type="name:serialPort"/>
      </Device>
	</DeviceCapability>
```
![](https://github.com/DFRobot/Win10IOT/raw/master/Window%2010%20IOT%20Beginner%20Kit/image33.png)

8.Change the Target to ARM:  
![](https://github.com/DFRobot/Win10IOT/raw/master/Window%2010%20IOT%20Beginner%20Kit/image34.png)  

9.Change the target device to Remote Machine:  
![](https://github.com/DFRobot/Win10IOT/raw/master/Window%2010%20IOT%20Beginner%20Kit/image35.png)  

10.Select your raspberry Pi on the network  
![](https://github.com/DFRobot/Win10IOT/raw/master/Window%2010%20IOT%20Beginner%20Kit/image36.png)  

11.Rebuild Solution  
![](https://github.com/DFRobot/Win10IOT/raw/master/Window%2010%20IOT%20Beginner%20Kit/image37.png)  

12.Coding into the MainPage.xaml.cs:  
![](https://github.com/DFRobot/Win10IOT/raw/master/Window%2010%20IOT%20Beginner%20Kit/image38.png)  

```
using System;
using System.Collections.Generic;
using System.IO;
using System.Linq;
using System.Runtime.InteropServices.WindowsRuntime;
using Windows.Foundation;
using Windows.Foundation.Collections;
using Windows.UI.Xaml;
using Windows.UI.Xaml.Controls;
using Windows.UI.Xaml.Controls.Primitives;
using Windows.UI.Xaml.Data;
using Windows.UI.Xaml.Input;
using Windows.UI.Xaml.Media;
using Windows.UI.Xaml.Navigation;

using Microsoft.Maker.Firmata;
using Microsoft.Maker.RemoteWiring;
using Microsoft.Maker.Serial;

// The Blank Page item template is documented at http://go.microsoft.com/fwlink/?LinkId=402352&clcid=0x409

namespace blink
{
    /// <summary>
    /// An empty page that can be used on its own or navigated to within a Frame.
    /// </summary>
    public sealed partial class MainPage : Page
    {
        UsbSerial usb;
        RemoteDevice arduino;
        private DispatcherTimer loopTimer, setupTimer;
        private const int LED_PIN = 13;
        private PinState pinValue;

        public MainPage()
        {
            this.InitializeComponent();

           // usb = new UsbSerial("VID_2341", "PID_8036");   //I've written in my device D directly Leonardo

            usb = new UsbSerial("VID_2341", "PID_0043");   //I've written in my device D directly UNO
            arduino = new RemoteDevice(usb);

            usb.ConnectionEstablished += OnConnectionEstablished;

            //SerialConfig.8N1 is the default config for Arduino devices over USB
            usb.begin(57600, SerialConfig.SERIAL_8N1);
        }

        private void OnConnectionEstablished()
        {
            System.Diagnostics.Debug.WriteLine("Connection Established");
            setupTimer = new DispatcherTimer();
            setupTimer.Tick += setup;
            setupTimer.Interval = TimeSpan.FromMilliseconds(3000);
            setupTimer.Start();
        }

        private void setup(object sender, object e)
        {
            setupTimer.Stop();
            System.Diagnostics.Debug.WriteLine("Setup");

            arduino.pinMode("A0", PinMode.ANALOG);
            arduino.pinMode(LED_PIN, PinMode.OUTPUT);

            loopTimer = new DispatcherTimer();
            loopTimer.Interval = TimeSpan.FromMilliseconds(1000);
            loopTimer.Tick += loop;
            loopTimer.Start();
        }

        private void loop(object sender, object e)
        {
            int theValue = arduino.analogRead("A0");
            System.Diagnostics.Debug.WriteLine(theValue);
            if (pinValue == PinState.HIGH)
            {
                arduino.digitalWrite(LED_PIN, PinState.LOW);
                System.Diagnostics.Debug.WriteLine("OFF");
                pinValue = PinState.LOW;
            }
            else
            {
                arduino.digitalWrite(LED_PIN, PinState.HIGH);
                System.Diagnostics.Debug.WriteLine("ON");
                pinValue = PinState.HIGH;
            }
        }
    }
}
```









