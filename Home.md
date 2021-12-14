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

## Pi setup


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

## Pi Code

```python
from picamera import PiCamera
from time import sleep
import threading
import serial
import smtplib, ssl
import RPi.GPIO as GPIO
import time
import board
import adafruit_lsm9ds1

#i2c = board.I2C()
#sensor = adafruit_lsm9ds1.LSM9DS1_I2C(i2c)
#GPIO Mode (BOARD / BCM)
GPIO.setmode(GPIO.BCM)
 
#set GPIO Pins
GPIO_TRIGGER = 18
GPIO_ECHO = 24
 
#set GPIO direction (IN / OUT)
GPIO.setup(GPIO_TRIGGER, GPIO.OUT)
GPIO.setup(GPIO_ECHO, GPIO.IN)
 
def dist():
    # set Trigger to HIGH
    GPIO.output(GPIO_TRIGGER, True)
 
    # set Trigger after 0.01ms to LOW
    time.sleep(0.00001)
    GPIO.output(GPIO_TRIGGER, False)
 
    StartTime = time.time()
    StopTime = time.time()
 
    # save StartTime
    while GPIO.input(GPIO_ECHO) == 0:
        StartTime = time.time()
 
    # save time of arrival
    while GPIO.input(GPIO_ECHO) == 1:
        StopTime = time.time()
 
    # time difference between start and arrival
    TimeElapsed = StopTime - StartTime
    # multiply with the sonic speed (34300 cm/s)
    # and divide by 2, because there and back
    distance = (TimeElapsed * 34300) / 2
    #print ("Measured Distance = %.1f cm" % distance)
    #send email if too sonar detects something too close
    if distance < 12:
        port = 465  # For SSL
        smtp_server = "smtp.gmail.com"
        sender_email = "alex4180test@gmail.com"  # Enter your address
        receiver_email = "alex4180test@gmail.com"  # Enter receiver address
        password = "abcD1234!"
        message = """\
        Subject: Hi there

        You seem to be too close to something."""
        
        context = ssl.create_default_context()
        with smtplib.SMTP_SSL(smtp_server, port, context=context) as server:
            server.login(sender_email, password)
            server.sendmail(sender_email, receiver_email, message)
    return distance

i = 0        
new_dist = []
while True:
    cam = PiCamera()
    dist_thread = threading.Thread(target=dist)
    dist_thread.start()
    dist_thread.join()
    new_dist.append(dist())
    print(new_dist)
    if new_dist[i] > new_dist[i - 1] + 2.0:
        cam.start_preview()
        time.sleep(5)
        cam.stop_preview()
    i += 1
    print(i)
    cam.close()
    time.sleep(3)
```