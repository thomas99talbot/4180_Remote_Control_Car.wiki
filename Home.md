# Bluetooth Remote Controlled Car 
By [Kelly Lord](https://github.com/hlord2000) and [Thomas Talbot](https://github.com/thomas99talbot)  
ECE4180-B  
Fall 2021  
## Demonstration Video 
[YouTube](https://youtu.be/_MT6d9xN1Pg)
## Description

* We built a Bluetooth-controlled vehicle with blind-spot detection, horn, LED light features, and a backup camera. The Adafruit BLE Module sends commands to the Mbed microcontroller to control a car built using the robot wheels and assembly in the 4180 parts kit. 

* The dual H-bridge drives the car wheels (with DC motors). 
* The class D amplifier, speaker, and flash on Mbed are used to play horn tones. 
* Two RGB LEDs on the left and right sides of the car serve as turn signals, daytime running lights, and blind-spot indicators. 
* Two LiDAR sensors are placed on the left and right sides of the car. An RGB LED that will turn green when objects are detected within 30 cm creates a blind-spot detection mechanism. 
* The "Adafruit Bluefruit BLE" mobile app controls the robot according to the following control table. 

| Adafruit Control Panel | Function |
| ----------------- | -------- |
| Button 1 'B1' | Honk the horn |
| Button 2 'B2' | Toggle the LED high-beams (blue) | 
| Button 3 'B3'| Apply brakes - slow down the motor speed | 
| Up Arrow 'B5' | Increase the forward speed of the motors |
| Down Arrow 'B6' | Increase the speed of the motors (in reverse) and engage the back up camera |
| Left Arrow 'B7' | Turn the car to the left and flash the left RGB LED (red) | 
| Right Arrow 'B8' | Turn the car to the right and flash the right RGB LED (red) | 

* The Raspberry Pi 4 connects to the Mbed over a USB serial port.
* The Pi Camera will face backward on the car and connect to the Pi 4 via the CSI interface. When the user selects the down arrow on the Adafruit BLE control panel, the Pi Camera displays a 30-second video of the car’s rear surroundings sent over an RTSP video stream that can be viewed on VLC media player. 

## Parts List 

| Part | Quantity | 
| ---- | ------- | 
|[mbed LPC1768](https://os.mbed.com/platforms/mbed-LPC1768/) | 1 | 
|[Robot Shadow Chasis](https://www.sparkfun.com/products/13301) | 1 | 
|[65mm Rubber Robot Wheels](https://www.sparkfun.com/products/13259)| 1 |
|[VL53L0X ToF Distance Sensors](https://www.adafruit.com/product/3317?gclid=Cj0KCQiAkZKNBhDiARIsAPsk0WjhluM8as9fckdYbHN2cLerca1Xcc_HjGisVqBdcyto2y1z2tljY9oaAvf_EALw_wcB) | 2 |
|[RGB LED](https://www.sparkfun.com/products/105)| 2 |
|[Speaker](https://www.sparkfun.com/products/11089)| 1 | 
|[Class D Audio Amplifier](https://www.sparkfun.com/products/11044) | 1 | 
|[Adafruit BLE Module](https://www.adafruit.com/product/2479)| 1 | 
|[Dual H Bridge Motor Driver](https://www.sparkfun.com/products/14450)| 1 | 
|[Shadow Chasis Motor (Pair)](https://www.sparkfun.com/products/13302) | 1 | 
| AA Batteries | 4 |
|[Anker PowerCore 20010 Portable Charger](https://www.amazon.com/gp/product/B00X5RV14Y/ref=ppx_yo_dt_b_asin_title_o02_s00?ie=UTF8&th=1) | 1 | 
|[Anker USB 3.0 to USB A cable](https://www.amazon.com/gp/product/B01A6F3WHG/ref=ppx_yo_dt_b_asin_title_o02_s00?ie=UTF8&psc=1)| 1 | 
| USB 3.0 to mini USB cable | 1 | 
| jumper wires for mbed connections | ~50 | 
| [Raspberry Pi 4 Model B ](https://www.raspberrypi.com/products/raspberry-pi-4-model-b/)| 1 | 
|[Raspberry Pi Camera Module 2](https://www.raspberrypi.com/products/camera-module-v2/) | 1 | 
| 370 Ohm Resistors | 6 | 




## Hardware Setup 

### Schematic
![Schematic](https://github.com/thomas99talbot/4180_Remote_Control_Car/blob/RPCode/Schematic.jpg)

### Hookup Guide for the Mbed LPC1768
**Note:** The Hookup Guide for the Mbed should be completed before the "Software Setup on the Mbed LPC1768".

**Step 1:** Assemble the Robot from the ECE4180 parts kit according to the tutorial at: https://www.youtube.com/watch?v=aJRYTqZu5OE.

**Step 2:** Dual H-Bridge Motor Driver Hookup 
![Dual H-Bridge Motor Driver](https://github.com/thomas99talbot/4180_Remote_Control_Car/blob/mbed/DualHBridge.png)  

|  Mbed LPC1768 Pin | Dual H-bridge Pin | 5V External Power Supply | 
| ------------- | ------------- | -------------------------- |
| p21  | PWMA | |
|  p5 | AIN1 | |
| p6| AIN2 | |
| Vout (3.3V) | STBY | |
| p7 | BIN1 | |
| p8 | BIN2 | |
| p22 | PWMB | |
| GND | GND | GND |
| | VM | 5V DC |
| Vout (3.3V) | VCC | |

| (Front Facing) Motor lead attachments | Dual H-bridge Pin |
| ------------------------ | ----------------- | 
| right motor red | A02 | 
| right motor black| A01 | 
| left motor black | B02 | 
| left motor red | B01 | 

**Step 3:** Adafruit BLE Module   
![Adafruit Bluetooth Module](https://github.com/thomas99talbot/4180_Remote_Control_Car/blob/mbed/Bluefruit.png)  
 
| Mbed LPC1768	| Adafruit BLE | 5V External Power Supply | 
| ------ | ------------| ------------------------ |
| GND |	GND | GND | 
| |	Vin (3.3-16V) | 5V DC | 
| nc |	RTS |
| Gnd |	CTS |
| p27 (Serial RX) | TXO |
| p28 (Serial TX) | RXI |

**Step 4:** Class D Audio Amp and Speaker

![Audio Amplifier](https://github.com/thomas99talbot/4180_Remote_Control_Car/blob/mbed_Helmut/images/MonoAudioAmp.jpg)
| LPC1768 | TPA2005D1 | Speaker |
|------|-----------|---------|
| P18  | IN+       |         |
| GND  | IN-       |         |
| Vout | PWR+      |         |
| GND  | PWR-      |         |
|      | OUT+      | +       |
|      | OUT-      | -       |

**Step 5:** RGB LEDs

![RGB LEDs](https://github.com/thomas99talbot/4180_Remote_Control_Car/blob/mbed_Helmut/images/LEDs.jpeg)
| Mbed LPC1768 | RGB LED 1 | RGB LED 2 |
|--------------|-----------|-----------|
| P25          | R         |           |
| P26          | G         |           |
| P19          | B         |           |
| P24          |           | R         |
| P23          |           | G         |
| P20          |           | B         |
| GND          | GND       | GND       |

Note: Attach a 370 Ohm resistor to each color input of the LEDs. 

**Step 6:** LiDAR Sensors

![ToF Sensors](https://github.com/thomas99talbot/4180_Remote_Control_Car/blob/mbed_Helmut/images/ToFSensor.jpg)
| Mbed LPC1768 | VL53L0X (Left) | VL53L0X (Right) | 5V External Power Supply 
|----------|--------------------|---------------------|-----------|
| P9       | SCL                | SCL                 | |
| P10      | SDA                | SDA                 | |
|          | Vin                | Vin                 | 5V |
| GND      | GND                | GND                 | GND |
| P11      | XSHUT              |                     | |
| P12      |                    | XSHUT               | |

Note: LiDAR sensors may need to be held in place with tape. 
### Hookup Guide for the Raspberry Pi 4 
**Note:** The Hookup Guide for the Pi 4 should be completed before the "Software Setup on the Raspberry Pi 4". 

**Step 1:** Create a Linux 16 GB uSD Boot Disk and boot Raspberry Pi OS (Buster) on the Pi 4. At the time of this writing, the latest Raspberry Pi OS (Bullseye) does not support the picamera. A legacy OS (Buster) will need to be installed. 
The easiest way to do this is by first installing [Raspberry Pi Imager](https://www.raspberrypi.com/software/). Then: 
* Connect an uSD card reader with the uSD card inside.

* Open Raspberry Pi Imager and install the desktop legacy OS by selecting: **Choose Operating System** > **Raspberry Pi OS (other)** > **Raspberry Pi OS (Legacy)**. As shown in the image below. 

![](https://github.com/thomas99talbot/4180_Remote_Control_Car/blob/RPCode/RaspPiOSVersion.png)

* Choose the uSD card you wish to write to.

* Click on the Write button to begin writing data to the uSD Card.

If you like to use a tool other than Raspberry Pi Imager to write to your uSD card, additional documentation can be found [here](https://www.raspberrypi.com/documentation/computers/getting-started.html). 
Once you have written the Raspberry Pi OS (Legacy) to your uSD card, insert the uSD card into the Pi's uSD card reader. 

**Step 2:** With the **power turned off**, attach the Raspberry Pi Camera Module 2 to the Pi 4. 

* Locate the Pi's Camera Module port.
* Carefully pull up on the edges of the port’s plastic clip. 
* Insert the Camera Module ribbon cable; be sure that the connectors at the bottom of the ribbon cable are facing the contacts in the port.
* Push the plastic clip back into place. 

Make sure the Pi's ribbon cable blue tab is facing the USB and Ethernet ports. As shown in the image below. 
![Raspberry Pi 4 With Pi Camera](https://github.com/thomas99talbot/4180_Remote_Control_Car/blob/RPCode/CameraCable.jpg)

**Step 3:** Power the Raspberry Pi 4 using a USB 3.0 to USB C cable from the Anker PowerCore 20010 Portable Charger to the Pi's USB C power input. 
![Powering On the Pi](https://github.com/thomas99talbot/4180_Remote_Control_Car/blob/RPCode/PowerOnPi.jpg)
The Raspberry Pi 4's red PWR light should turn on. 

**Step 4:** Connect the Pi's HDMI0 port to an HDMI input on a monitor. Also, connect a wireless mouse and a wireless keyboard as seen in the image below. 
![Pi With Keyboard and Mouse](https://github.com/thomas99talbot/4180_Remote_Control_Car/blob/RPCode/Pi%204%20with%20keyboardPower.jpg)   

**Step 5:** Place the Anker portable charger and the Pi 4 onto the Shadow Chasis with the Pi Camera facing the rear. 

**Step 6:** Connect the Pi 4 to the Mbed LPC1768 using a USB 3.0 to mini USB cable. The Mbed LPC1768 will receive power as well as data over the USB cable. The Pi camera may need to be held vertically in place with tape. When the "Software Setup on the Raspberry Pi 4" is complete, disconnect the Pi from the monitor, keyboard, and mouse. 
![](https://github.com/thomas99talbot/4180_Remote_Control_Car/blob/mbed/PiAndMbed.jpg)

## Software Setup 
### Software on the Mbed LPC1768 
**Instructions**: Before connecting the Mbed to the Raspberry Pi 4, import this [project](https://github.com/thomas99talbot/4180_Remote_Control_Car/tree/mbed_Helmut/src) into your Mbed cloud compiler. Compile the [main.cpp](https://github.com/thomas99talbot/4180_Remote_Control_Car/blob/mbed_Helmut/src/main.cpp) program to the Mbed. Unplug the Mbed from your PC, and connect it to the Pi using a USB 3.0 to mini USB cable. 

**Description of main.cpp:**
* Thread 1 (Indicator): The RGB LEDs are managed using this thread.  Flags are set to determine the operating mode of the left and right LED.  For instance, when turning right, the right LED will flash to indicate a direction change.  The LEDs are also used to detect objects in the robot's blind spot.  
* Thread 2 (Bluetooth): Commands from the Adafruit BLE are taken using this thread.  The control pad on the Bluefruit Connect app is used to send the following commands:
     * Button 1: Blow horn
     * Button 2: Toggle high beams
     * Button 3: Brake
     * Arrow Buttons: Move car
* Thread 3 (Speed Control): Manages the speed of the motors as set by thread 2.
* Thread 4 (Blindspot Monitoring): Interfaces with the two ToF sensors over I2C in order to read distance to closest object.  If an object is within a defined range, a blind spot bool is set to true.  The warning light is then handled by thread 1.
* Thread 5 (Backup Camera): This thread interfaces with the Raspberry Pi, notifying the Pi when the car is moving in reverse.  A bit is set on the Mbed and read by the Pi, triggering the backup camera.
### Software Setup on the Raspberry Pi 4 

**Step 1:** Before hooking up the Pi to the Remote Control Car Chasis, download the [subprocess_backup_cam.py](https://github.com/thomas99talbot/4180_Remote_Control_Car/blob/RPCode/subprocess_backup_cam.py) script and the [video_stream.sh](https://github.com/thomas99talbot/4180_Remote_Control_Car/blob/RPCode/video_stream.sh) bash script to the Pi's SD card. You can use a USB stick to transfer the file over if the Pi's web browser is too slow. 

**Step 2:** On line 28 of the [subprocess_backup_cam.py](https://github.com/thomas99talbot/4180_Remote_Control_Car/blob/RPCode/subprocess_backup_cam.py), ensure that the file path to the [video_stream.sh](https://github.com/thomas99talbot/4180_Remote_Control_Car/blob/RPCode/video_stream.sh) matches where you saved the video_stream.sh bash script on the Pi. Edit the "subprocess_backup_cam.py" file and resave it. See the image below. 
![](https://github.com/thomas99talbot/4180_Remote_Control_Car/blob/RPCode/pathToBash.png)

**Step 3:** On the Pi 4, enable VNC (optional) and Camera interfaces on the Pi. To do this graphically:

* On your Raspberry Pi, boot into the graphical desktop.

* **Select Menu › Preferences › Raspberry Pi Configuration › Interfaces**.

* Ensure VNC and Camera is Enabled. 
![Pi 4 Interfaces](https://github.com/thomas99talbot/4180_Remote_Control_Car/blob/RPCode/PiInterfaceSettings.png)

**Step 4:** Install [VLC](https://www.videolan.org/) on a laptop and connect to WiFi using GTother if you are on the GT campus. 

**Step 5:** Determine the Pi's IP address. If you are on the GT campus, connect to WiFi using GTother. If you are off campus, ensure that the Pi is on the same IP subnet as the laptop. In the Pi's terminal application type "ifconfig". The IP address is shown for the "wlan0" interface. 
![Pi IP address](https://github.com/thomas99talbot/4180_Remote_Control_Car/blob/RPCode/FindingIPAddress.png) 
In this example, the Pi's IPv4 address is 172.16.112.224. Note that your Pi will likely have a different IP address. We will need this IP address later when connecting the Pi's backup camera video stream over VLC. 

**Step 6:** While the Pi is connected to a monitor, keyboard, and mouse, open [subprocess_backup_camp.py](https://github.com/thomas99talbot/4180_Remote_Control_Car/blob/RPCode/subprocess_backup_cam.py) in the Thonny Python IDE and hit the green "Run" button. As seen in the image below. 
![](https://github.com/thomas99talbot/4180_Remote_Control_Car/blob/mbed/ThonnyIDE.png)

If the script fails to run, double check that the Mbed is plugged into the USB serial port with device name "/dev/ttyACM0".

The script reads characters over the USB port by opening up "/dev/ttyACM0". If the character "b'1'" is received from the Mbed then the [video_stream.sh](https://github.com/thomas99talbot/4180_Remote_Control_Car/blob/RPCode/video_stream.sh) bash script is called.

`sudo raspivid -o - -t 30000  -w 800 -h 600 --nopreview -fps 12 | cvlc -vvv stream:///dev/stdin --sout '#rtp{sdp=rtsp://:8080/}' :demux=h264`

The "video_stream.sh" bash script is shown in the code above. It runs a command that pipes video stream output from the raspivid command. 

-o is the output, set to none. 

-t is the length of the video clip, set to 30000 ms (30 s). 

-w and -h are the width and height of the video, 800 x 600 pixels. 

-fps is the frames per second for the video stream, a lower value like 12 should minimize dropouts. 

| cvlc is a pipe that takes the output from the raspivid command and streams the video using an h264 encoding via real time streaming protocol (RTSP) over TCP.

**Step 7:** Disconnect the Raspberry Pi 4's HDMI0 port from the monitor. 
  
**Step 8:** When the remote control car is in reverse you can view the video stream of the backup camera from a laptop on the same IP subnet. To connect to the backup camera, open up VLC and select **File>Open Network...**. 

Type in the network URL "rtsp://pi_ip_address:8080/" using the Pi's IP address found in Step 4. In this example, the network URL of the Pi is "rtsp://172.16.112.24:8080/". As shown in the image below. 
![](https://github.com/thomas99talbot/4180_Remote_Control_Car/blob/mbed/VLCNetworkURL.png) 
When the remote control car is in reverse, select **Open** for the network stream to the Pi's IP address. A 30-second backup camera video with a 2-5 second time delay should display on the laptop. 








	



