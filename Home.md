# Police car
**Team members:** Alex Chanthapaeng, Will Zeiher and Pavan Vattyam

## Project Idea
Our idea was to build a Bluetooth-controlled police car robot that drives around and plays sound. This robot uses the 4180 robot kit and runs off the mbed. The robot is controlled with the adafruit BLE app which sends Bluetooth commands to the mbed. The car also has a backup camera which is run using the raspberry pi 3. The live feed can be displayed using VNC player.

## System diagram
![](https://github.com/vattyamp/4180_project/blob/main/schematic_4180.drawio2.png)

## Parts

* MOSFET Dual H-bridge Breakout TB6612FNG (https://www.pololu.com/product/713)
* Adafruit Bluefruit LE UART Friend - Bluetooth Low Energy (BLE) (https://learn.adafruit.com/introducing-the-adafruit-bluefruit-le-uart-friend)
* MBED - LPC1768 (https://www.sparkfun.com/products/9564)
* Class D Audio Amp Breakout - TPA2005D1 (https://www.sparkfun.com/products/11044)
* Speaker (https://www.sparkfun.com/products/9151)
* RGB Led (https://www.sparkfun.com/products/105)
* Sparkfun's Magician Robot Base Kit (http://www.sparkfun.com/products/10825)
* 4 AA battery pack 

## Wiring

### Speaker

| Mbed   | Amp| Speaker|
| ----------- | ----------- | ----------- |
| Gnd         |pwr - (gnd), in -        | |
| Vout (3.3V) or 5V       | pwr +        | |
|p26 (PWM)    |      	in +||
|-    |      	out +| +|
|-    |      	out -| -|
|p18   |      	S||

### Dual h bridge

| Mbed   | H-Bridge|
| ----------- | ----------- |
| p25         |PWM Left   | 
| p5         |fwd  Left  | 
| p6         |rev Left | 
| p24         |PWM Right | 
| p7         |fwd  Right | 
| p8         |rev Right | 
| Gnd         |Gnd   | 
| 5v         |Vcc | 
| 5v        |/STBY  | 

### Bluetooth module

|mbed	|Adafruit BLE|
| ----------- | ----------- |
|gnd	|gnd|
|VU(5v)	|Vin (3.3-16V)|
|nc	|RTS|
|Gnd	|CTS|
|p27 (Serial RX)|	TXO|
|p28 (Serial TX)|	RXI|

### RGB LED

|mbed	|Adafruit BLE|
| ----------- | ----------- |
|p19 |Red pin|
|nc	|Green pin|
|p20	|Blue pin|

### Ultra sonic

|mbed LPC1768|	HC-SR04| Pi|
| ----------- | ----------- |----------- |
|Vu (5V)	|Vcc|5v|
|Gnd	|Gnd|Gnd|
|p15	|trig|GPIO 18|
|p16	|echo|GPIO 24 (with 3.3v voltage divider)|

## Robot

![](https://github.com/vattyamp/4180_project/blob/main/car1.jpg)

![](https://github.com/vattyamp/4180_project/blob/main/car2.jpg)

