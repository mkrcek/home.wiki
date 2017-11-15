# User story: 
* As a car driver, I want to use iPhone to open and close my Garage Door 
* Configure and control the Garage Door over HTTP GET and POST

How does it work?
-

I was thinking how to measure the distance the best way. So, this is my result: measure distance on the top-rail.

1. Arduino with an Ultrasonic Sensor on the Garage engine. The direction is toward to the Door - so, it is not moving.
2. Put/Attache a little "paperboard" on the Door side /on the rail. When Door is opened, Paperboard is near to Arduino (minimum distance), when the door is closed, Paperboard is on the other side (maximum distance). 

Ingredients:
- 
* iPhone: with HomeKit
* Device: Arduino + Relay + Ultrasonic Sensor(HYSRF05) + SW (garage-door-opener.ino)
* Server: HW (RPi, PC with win, mac, linux, Synology ...) + SW in GoLang (garage-door-opener.go)
* Garage: with Door & Engine :-) (i have FAAC)


***

# Device: Arduino

Ingredients:
1. Arduino: WiFi D1 R2 ESP 8266
2. Relay: to switch (press) the Garage Door engine
3. Ultrasonic Sensor (HYSRF05)


0)Device scheme:
- 
* PIN[5] - Relay
* PIN[6] - Ultrasonic echo
* PIN[7] - Ultrasonic trigger

1)Device setup:
- 
You get the configuration when you call HTTP GET of your Arduino, e.g. 
        
          GET http://192.168.100.22/door/config

and you receive JSON: 

         {"DoorMaxCm":100,"DoorMinCm":10,"setDoorDelay":1000}

* DoorMaxCm: is the maximum distance of your garage door, when it is close
* DoorMinCm: is the minimum distance of your garage door, when it is close
* setDoorDelay: how often the distance is measured (in milliseconds)

**1a) Change DoorMaxCm**

* SW measure the distance automaticaly. Just to do following steps:
* Close the garage traditional way (max Length from ultrasonic sensor)
* send to Arduino HTTP POST , e.g. 

         POST http://192.168.100.22/door/config

with message 

      {"setDoorMax":true, "setDoorMin":false, "setDoorDelay":1000}

**1b) Change DoorMinCm**

* Open the garage traditional way (min Length from ultrasonic sensor)
* send to Arduino HTTP POST , e.g. 192.168.100.22/door/config with message {"setDoorMax":false, "setDoorMin":true, "setDoorDelay":1000}

**1c) Change setDoorDelay**

* If you think you want to change the speed od "measurement" - change the parameter.
* send to Arduino HTTP POST , e.g. 192.168.100.22/door/config with message {"setDoorMax":false, "setDoorMin":false, "setDoorDelay":1000}

Check the setup / configuration with HTTP GET 192.168.100.22/door/config and you can see more actual parameters e.g. {"DoorMaxCm":258,"DoorMinCm":4,"setDoorDelay":1000}


2)GET Current Door Position
-
Super Easy, just to call HTTP GET

     GET http://192.168.100.22/door

and you get message like: 

     {"door":0,"CurrentDoorState":1,"TargetDoorState":1,"TargetDoorOpen":100,"ObstructionDetected":false}

* door : is the doorPosition in percentage. 0 is close, 100 is open 100%
* CurrentDoorState: Actual activity of the door like Open = 0; Closed = 1; Opening = 2; Closing = 3; Stopped = 4;
* TargetDoorState: Target position of the door like Open = 0; Closed = 1;
* TargetDoorOpen: Target position in percentage (not implemented yet) like Open 40 %
* ObstructionDetected: "true" when Door is stoped by any reason between 0-100, "false" - no problem 
  

3)POST Target Door Position
-

Super Easy too :-) Send HTTP POST 

     POST http://192.168.100.22/door

with message : 

     {"TargetDoorState":1,"TargetDoorOpen":0}

* TargetDoorState: Target position of the door like Open = 0; Closed = 1;
* TargetDoorOpen: Target position in percentage (not implemented yet) like Open 40 %
  


***

# GO-server






# How to measure: Garage door (open size)


In my project I use Ultrasonic sensor HYSRF05. 

Very fast, accurate measurement +/- 1cm on 4meters, narrow beam 

## Arduino scheme
### HYSRF05 

![Arduino: ultrasonic](https://github.com/mkrcek/home/blob/master/wiki_img/arduino-ultrasonic.png)

***

***

***
