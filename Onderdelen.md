# Onderdelen
[Ga terug naar Home](https://github.com/LukasMert/Birbox_Owncloud_Python/wiki)

## Raspberry Pi 4
De Raspberry Pi is het hart van ons project, vanuit hier gaat al de scripts en het file platform op uitgevoerd worden.
Ook worden hier de PIR Sensor en de camera module op aangesloten.
 
![alt text](https://upload.wikimedia.org/wikipedia/commons/thumb/f/f1/Raspberry_Pi_4_Model_B_-_Side.jpg/300px-Raspberry_Pi_4_Model_B_-_Side.jpg "Raspberry Pi 4")

Het **Operating System** dat gebruik word is Raspios. Dit is een linuxdistributie die geoptimaliseerd is om op een raspberry pi te gebruiken. Raspios is een fork van Rasbian die als live system op een sd-card kan uitgevoerd worden

### Specificaties

+ Broadcom BCM2711, Quad core Cortex-A72 (ARM v8) 64-bit SoC @ 1.5GHz
+ 2GB, 4GB or 8GB LPDDR4-3200 SDRAM (depending on model)
+ 2.4 GHz and 5.0 GHz IEEE 802.11ac wireless, Bluetooth 5.0, BLE
+ Gigabit Ethernet
+ 2 USB 3.0 ports; 2 USB 2.0 ports.
+ Raspberry Pi standard 40 pin GPIO header (fully backwards compatible with previous boards)
+ 2 × micro-HDMI ports (up to 4kp60 supported)
+ 2-lane MIPI DSI display port
+ 2-lane MIPI CSI camera port
+ 4-pole stereo audio and composite video port
+ H.265 (4kp60 decode), H264 (1080p60 decode, 1080p30 encode)
+ OpenGL ES 3.0 graphics
+ Micro-SD card slot for loading operating system and data storage
+ 5V DC via USB-C connector (minimum 3A*)
+ 5V DC via GPIO header (minimum 3A*)
+ Power over Ethernet (PoE) enabled (requires separate PoE HAT)
+ Operating temperature: 0 – 50 degrees C ambient

## Camera module Raspberry Pi 4

De camera module heeft een camera waarmee je beelden kan opnemen.

![alt text](https://5.imimg.com/data5/WX/SY/MY-9353586/raspberry-pi-camera-module-with-cable-5mp-500x500.jpg)

### Specificaties
+ Fully Compatible with Both the Model A and Model B Raspberry Pi
+ 5MP Omnivision 5647 Camera Module
+ Still Picture Resolution: 2592 x 1944
+ Video: Supports 1080p @ 30fps, 720p @ 60fps and 640x480p 60/90 Recording
+ 15-pin MIPI Camera Serial Interface - Plugs Directly into the Raspberry Pi Board
+ Size: 20 x 25 x 9mm
+ Weight 3g
+ Fully Compatible with many Raspberry Pi cases

### Aansluiting
![Camera aansluiting](https://github.com/DriesDebouver/Smart-IoT-Birdhouse/blob/main/connect-camera.gif)


## PIR Sensor (Bewegingssensor) 

De PIR Sensor word gebruikt om te kijken of er een vogel in het vogelhuisje zit of niet. Als dit wel het geval is zal de camera beginnen met opnemen.

| HC-SR501 Pin | Raspberry Pi Pin | Raspberry Pi Functie |
| :---:      |     :---:      |          :---: |
| GND  | 6 | GND |
| VCC     | 4  |5V|
| OUTPUT   | 7  | GPIO 4   |

### Aansluiting
![PIR Sensor aansluiting](https://cyberpi.nl/wp-content/uploads/2017/09/pir_motion_sensor.png)