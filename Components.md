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

## Voeding
### 4.1	Universal Power 12 Volt 35Ah rechargable [Link](https://www.ebay.com/itm/Mighty-Max-12V-35Ah-U1-UPS-Battery-Replaces-30Ah-Yuasa-NPC30-12-NPC-30-12/191117520159?hash=item2c7f7ded1f:g:h3cAAOSwXi1dem6L)

+ Voltage: 12 Volt
+ Amperage: 35 AH
+ Chemistry: SLA, AGM
+ 7.68 in x 5.16 in x 7.13 in
+ Weight: 23.15 Lbs

### 4.2	6V/12V 5A/10A Solar Controller PWM Charge Regulator [Link](https://www.banggood.com/6V-or-12V-5A-or-10A-Solar-Controller-PWM-Charge-Regulator-With-Intelligent-LED-Indicator-p-1204284.html?akmClientCountry=BE&p=6M18014358398201604L&cur_warehouse=CN)

+ Oplaadmodus: PWM 
+ Systeemstroom: 5A / 10A 
+ Spanning: 6V / 12V 
+ Ingangsvermogen: ≤30W / ≤60W 
+ Overbelasting, kortsluiting : 1,5 keer nominale stroom , vijf minuten vrij; vijf minuten om te herstellen 
+ Nominale spanning nullaststroom: ≤6mA zonnecontroller.

### 4.3	DC-DC 5V 3A Power Supply Module Regulator Module 24V 12V 9V To 5V [Link](https://www.banggood.com/5pcs-DC-DC-5V-3A-Power-Supply-Module-Buck-Step-Down-Regulator-Module-24V-12V-9V-To-5V-Fixed-Output-p-1198421.html?p=6M18014358398201604L&cur_warehouse=CN)

+ Ingangsspanning: 7 - 26V 
+ Uitgangsspanning: 5V 
+ Uitgangsstroom: 3A (Max), de stroom moet binnen 1,6A worden geregeld voor lange werkdagen 
+ Conversie-efficiëntie: 96% (Max) 
+ Uitgangsrimpel: <30mV 
+ Bedrijfstemperatuur: -40 ℃ - 85 ℃ 
+ Afmetingen: 22,3 x 17 x 4,2 mm (L x B x H)

### 4.4	18V 5A Solar Panel Monocrystalline [Link](https://www.amazon.com/Renogy-50W-Monocrystalline-Solar-Panel/dp/B00DVPPFDS)

+ Output Cables: 1.12 ft  
+ Connectors: MC4 Connectors
+ Maximum Power: 50W  
+ Maximum System Voltage: 600V DC (UL)
+ Optimum Operating Voltage (Vmp): 18.50V  
+ Open-Circuit Voltage (Voc): 22.70V
+ Optimum Operating Current (Imp): 2.70A  
+ Short-Circuit Current (Isc): 2.84A
+ Weight: 9.9lbs   
+ Dimensions: 24.8 x 21.3 x 1.2


