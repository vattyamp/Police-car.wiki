# Project Description
**Team members:** Alex Chanthaphaeng, Will Zeiher and Pavan Vattyam

## Project Idea
Our idea was to build a Bluetooth-controlled police car robot that drives around, plays a siren, has flashing blue and red LEDs, stops when too close to an object, and alerts user if too close to an object via email. This robot uses the 4180 robot kit and runs off the mbed. The robot is controlled with the adafruit BLE app which sends Bluetooth commands to the mbed. The car also has a backup camera which is run using the raspberry pi 3. The live feed can be displayed using VNC player.

## System diagram
![](https://github.com/vattyamp/4180_project/blob/main/schematic_4180.drawio2.png)

## Future work
* Have the Pi and Mbed communicate with each other.
* Have the video stream from the Pi instead of using VNC.
* Work on having sonar work more effectively/replace sonar.

# Project setup

## Parts

* MBED - LPC1768 (https://www.sparkfun.com/products/9564)
* Raspberry Pi 3 Model B+ (https://www.raspberrypi.com/products/raspberry-pi-3-model-b-plus/)
* MOSFET Dual H-bridge Breakout TB6612FNG (https://www.pololu.com/product/713)
* Adafruit Bluefruit LE UART Friend - Bluetooth Low Energy (BLE) (https://learn.adafruit.com/introducing-the-adafruit-bluefruit-le-uart-friend)
* Class D Audio Amp Breakout - TPA2005D1 (https://www.sparkfun.com/products/11044)
* Speaker (https://www.sparkfun.com/products/9151)
* RGB Led (https://www.sparkfun.com/products/105)
* Sparkfun's Magician Robot Base Kit (http://www.sparkfun.com/products/10825)
* 2x 4xAA battery pack
* 2x HC-SR04 Ultrasonic Sensors (https://www.sparkfun.com/products/15569) 
* Portable power bank (powers the pi) 
* Pi camera (https://www.raspberrypi.com/products/camera-module-v2/)

## Pi setup

Install the Pi Camera Module

https://projects.raspberrypi.org/en/projects/getting-started-with-picamera

Install RPi.GPIO

https://www.raspberrypi-spy.co.uk/2012/05/install-rpi-gpio-python-library/

Install stmplib

https://www.instructables.com/Send-Email-Using-Python/ 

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
|p16	|echo|GPIO 24 (with 3.3v voltage divider as shown: https://tutorials-raspberrypi.com/raspberry-pi-ultrasonic-sensor-hc-sr04/)|

## Robot

![](https://github.com/vattyamp/4180_project/blob/main/car1.jpg)

![](https://github.com/vattyamp/4180_project/blob/main/car2.jpg)

![](https://github.com/vattyamp/4180_project/blob/main/email.PNG)

## Demo Video

[Demo video](https://drive.google.com/file/d/1axcvMjsnW2yTiJUpnYIOm39aiaxQP2cg/view?usp=sharing)

## Mbed code Main.cpp

```cpp
#include "mbed.h"
#include "rtos.h"
#include "ultrasonic.h"
#include "Motor.h"
AnalogOut speaker(p18);
Ticker sampletick;
DigitalOut myled(LED1);
RawSerial blue(p28,p27);
Motor leftMotor(p25,p5,p6);
Motor rightMotor(p24,p7,p8);
//Plays Audio Clip using Array in Flash
//8-bit audio samples used
//setup const array in flash with audio values 
//from free wav file conversion tool at
//http://ccgi.cjseymour.plus.com/wavtocode/wavtocode.htm
//see https://os.mbed.com/users/4180_1/notebook/using-flash-to-play-audio-clips/
#include "testSiren.h"

#define sample_freq 48000.0
//get and set the frequency from wav conversion tool GUI


class RGBLed
{
public:
    RGBLed(PinName redpin, PinName greenpin, PinName bluepin);
    void write(int red,int green, int blue);
private:
    DigitalOut _redpin;
    DigitalOut _greenpin;
    DigitalOut _bluepin;
};
 
RGBLed::RGBLed (PinName redpin, PinName greenpin, PinName bluepin)
    : _redpin(redpin), _greenpin(greenpin), _bluepin(bluepin)
{
    //50Hz PWM clock default a bit too low, go to 2000Hz (less flicker)
    //_redpin.period(0.0005);
}
 
void RGBLed::write(int red,int green, int blue)
{
    _redpin = red;
    _greenpin = green;
    _bluepin = blue;
}
//class could be moved to include file
RGBLed myRGBled(p19,p17,p20); //RGB PWM pins
int sonarInterrupt;

void sonar(int distance){
     printf("Distance %.6f ft\r\n", (distance * 0.00328084)); 
     if((distance * 0.00328084) < 0.4){
         sonarInterrupt = 1;
         leftMotor.speed(0.0);
         rightMotor.speed(0.0);
         wait(3.0);
     }
     else {
         sonarInterrupt = 0;  
     } 

}


ultrasonic mu(p15, p16, .1, 1, &sonar);

int forwardVar;
int backwardVar;
int leftVar;
int rightVar;
int i=0;


union short_or_char {
    short s;
    char  c[2];
};

union short_or_char sample;


//interrupt routine to play next audio sample from array in flash
void audio_sample ()
{
    sample.c[1] = sound_data[i];
    speaker.write_u16(sample.s);
    i++;
    if (i>= NUM_ELEMENTS) {
        i = 0;
        sampletick.detach();
        myled = 0;
    }
}



void move(){
    if(forwardVar == 1){  //right turn
        leftMotor.speed(0.5);
        rightMotor.speed(0.5);
    }
    else if(backwardVar == 1){  //left turn
        leftMotor.speed(-0.5);
        rightMotor.speed(-0.5);
    } 
    else if(leftVar == 1){  //backwards
        leftMotor.speed(-0.4);
        rightMotor.speed(0.4);
    }
    else if(rightVar == 1){ //forward
        leftMotor.speed(0.5);
        rightMotor.speed(-0.5);
    }  
    else {
        leftMotor.speed(0.0);
        rightMotor.speed(0.0);
    }      
}

void runRGB(){
        
        myRGBled.write(1.0,0.0,0.0); //red
        wait(0.1);
        myRGBled.write(0.0,0.0,0.0); //red
        wait(0.1);
        myRGBled.write(0.0,0.0,1.0); //blue
        wait(0.1);
        myRGBled.write(0.0,0.0,0.0); //red
        wait(0.1);
        
    
}



void lightDriver() {
    while(true) {
        runRGB(); Thread::wait(100);   
    }   
}

void sonarDriver() {
    while(true) {
        mu.checkDistance(); Thread::wait(50); 
    }   
}


void moveDriver(){
    while(true){
        move(); Thread::wait(100);   
    }
}


void soundDriver() {
    while(true) {
        sampletick.attach(&audio_sample, 1.0 / sample_freq); Thread::wait(10);
    }
}

int main()
{
    sample.c[0] = 0; //setup fast byte to short conversion using union
    Thread t1;
    Thread t2;
    Thread t3;
    Thread t4;
    
    char bnum=0;
    char bhit=0;
    forwardVar = 0;
    backwardVar = 0;
    leftVar = 0;
    rightVar = 0; 
    
    mu.startUpdates();
    
    t1.start(callback(soundDriver));
    t2.start(callback(sonarDriver));
    t3.start(callback(lightDriver));
    t4.start(callback(moveDriver));
   
    while(1) {
        if (blue.getc()=='!') {
            if (blue.getc()=='B') { //button data packet
                bnum = blue.getc(); //button number
                bhit = blue.getc(); //1=hit, 0=release
                if (blue.getc()==char(~('!' + 'B' + bnum + bhit))) { //checksum OK?
                    //myled = bnum - '0'; //current button number will appear on LEDs
                    switch (bnum) {
                        case '1': //number button 1
                            if (bhit=='1') {
                                //add hit code here
                                
                                //binVal+=1;
                                
                            } else {
                                //add release code here
                            }
                            break;
                        case '2': //number button 2
                            if (bhit=='1') {
                                //add hit code here
                                
                                //radius += 10;
                              
                            } else {
                                //add release code here
                            }
                            break;
                        case '3': //number button 3
                            if (bhit=='1') {
                                //add hit code here
                                
                                //radius -= 10;
                                
                            } else {
                                //add release code here
                            }
                            break;
                        case '4': //number button 4
                            if (bhit=='1') {
                                //add hit code here
                                
                                //sdVal += 1;
                            } else {
                                //add release code here
                            }
                            break;
                        case '5': //button 5 up arrow
                            if (bhit=='1') {
                                //add hit code here
                                
                                if(sonarInterrupt == 0){
                                    rightVar = 1;
                                }
                                else if(sonarInterrupt == 1){
                                    rightVar = 0;
                                    leftMotor.speed(0.0);
                                    rightMotor.speed(0.0);  
                                }
                                else {
                                    rightVar = 0;
                                }
                                
                            
                                
                            } else {
                                //add release code here
                                rightVar = 0;
                            }
                            break;
                        case '6': //button 6 down arrow
                            if (bhit=='1') {
                                //add hit code here
                                
                                leftVar = 1;
                                
                            } else {
                                //add release code here
                                leftVar = 0;
                            }
                            break;
                        case '7': //button 7 left arrow
                            if (bhit=='1') {
                                //add hit code here
                                backwardVar = 1;
                            } else {
                                //add release code here
                                backwardVar = 0;
                            }
                            break;
                        case '8': //button 8 right arrow
                            if (bhit=='1') {
                                //add hit code here
                                forwardVar = 1;
                            } else {
                                //add release code here
                                forwardVar = 0;
                            }
                            break;
                        default:
                            break;
                    }
                }
            }
        }
    }
}
```

## Raspberry Pi Python Code

```python
from picamera import PiCamera
from time import sleep
import threading
import smtplib, ssl
import RPi.GPIO as GPIO
import time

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
        sender_email = "**********"  # Enter your email address
        receiver_email = "**********"  # Enter receiver email address
        password = "**********" # Enter your email password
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