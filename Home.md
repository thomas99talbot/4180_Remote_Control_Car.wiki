# Bluetooth Remote Controlled Car 
### by Kelly Lord and Thomas Talbot 
### ECE4180-B Fall 2021
### Demonstration Video: 

### Introduction 


### Description

* We built a Bluetooth-controlled vehicle with blind-spot detection, horn, LED light features, and a backup camera. The Adafruit BLE Module will send commands to the Mbed microcontroller to control a car built using the robot wheels and assembly in the 4180 parts kit. 
* We used a dual H-bridge to drive the car wheels (with DC motors). 
* The class D amplifier, speaker, and microSD card (or the flash on Mbed) will be used to play horn tones. 
* RGB LEDs on the left and right sides of the robot will serve as turn signals, headlights, and blind spot indicators. 
* Two LiDAR sensors will be placed on the left and right-hand side of the car. An RGB LED that will light up orange when objects are detected within a certain threshold creating a blind-spot detection mechanism. 
*The "Adafruit Bluefruit BLE" mobile app will be used to control the robot according to the following control table. 

| Adafruit Control Pannel | Function |
| ----------------- | -------- |
| Button 1 'B1' | Honk the horn |
| Button 2 'B2' | Turn on the front RGB LEDs headlights (white) | 
| Button 3 'B3'| Apply Brakes - slow down the motor speed and turn on the red brake-lights | 
| Up Arrow 'B5' | Increase speed of the motors |
| Down Arrow 'B6' | Decrease the speed of the motors and engage the back up camera |
| Left Arrow 'B7' | Turn the car to the left and flash the left RBG LED (red) | 
| Right Arrow 'B8' | turn the car to the right and flash the right RGG LED (red) | 

| 
The forward arrow will drive the robot forward at an increasing speed, the down arrow will move the robot backward at a decreasing speed. The left arrow turns the robot left (by driving one wheel forward and another wheel in reverse) and simultaneously flashes the left turning LED. 

The right arrow turns the robot to the right and simultaneously flashes the right turning LED. Button ‘1’ on the app will honk the horn on the car. Button ‘2’ will turn on the front white LED headlights. Button ‘3’ will serve as the brake (decreasing the speed of the robot by a fixed amount each time the button is pressed). When button ‘3’ is pressed, the back red LED brake lights will turn on. 
	
* The Pi Camera will face backward on the car. When the user selects the down arrow to put the car in reverse, the Pi Camera will display a 5 second video of the car’s rear surroundings on a remote desktop screen over VNC viewer.  

# Hardware Setup 

# Hookup Guide

* Assemble the Robot from the 4180 parts kit according to the tutorial at: https://www.youtube.com/watch?v=aJRYTqZu5OE

* Dual H-Bridge Motor Driver Hookup 

|  Mbed Pin | Dual H-bridge Pin | 5V External Battery Supply | 
| ------------- | ------------- | -------------------------- |
| p21  | PWMA  |
|  p5 | AIN1  |
| p6| AIN2 |
| Vout (3.3V) | STBY | 
| p7 | BIN1 |
| p8 | BIN2 | 
| p22 | PWMB |
| GND | GND | GND |
| | VM | 5V DC |
| Vout (3.3V) | VCC | 

| Motor lead attachments | Dual H-bridge Pin 
| ------------------------ | ----------------- | 
| right motor red | A01 |
| right motor black| A02 |
| left motor black | B02 |
| left motor red | B01 |

* Adafruit BLE Module 

| mbed	| Adafruit BLE | 5V External Power Supply | 
| ------ | ------------| ------------------------ |
| GND |	GND | GND | 
| |	Vin (3.3-16V) | 5V DC | 
| nc |	RTS |
| Gnd |	CTS |
| p27 (Serial RX) | TXO |
| p28 (Serial TX) | RXI |




	



