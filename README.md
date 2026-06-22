## MINI PROJECT REPORT ON : SMART BRIDGE 

## **ABSTRACT** 

The objective of this project is to monitor the flood situation and lift the bridge in case of danger in the form of buzzer sound. A smart is one that bridge senses some significant condition of its environment or behaviour and then automatically reacts to that condition. 

## INTRODUCTION 

Floods lead to a vast loss of life and property in many countries. But in developing countries the lack of leads to more loss of life and proper technology property due to floods. Bridges are important in the modern world. Bridges add beauty to the roads. Bridge failures are one of the most important infrastructure problems in the world. It often leads to catastrophic loss of restricted commerce. consequences, life, Whenever there is a disaster there is loss of lives, damage to the public property. 

## COMPONENTS 

- 1.Arduino uno and cable. 

- 2.2x servo motor. 

- 3.Soil moisture sensor. 

- 4.Bread board. 

- 5.Jumper wires. 

- 6.Foam sheet. 

- 7.743 liquid. 

## PROCEDURE: 

Here are the basic steps to create this project: 

1.Build the bridge: Construct the bridge using appropriate materials and make sure it can move up and down based on the input from the servo motor. 2.Install the servo motor: Install the servo motor on the bridge and connect it to the Arduino. 

- 3.Connect the moisture sensor: Connect the moisture sensor to the Arduino and position it near the water to detect changes in water level. 

- 4.Write the code: Write a for the Arduino that program 

- will read the moisture sensor data and control the servo motor to adjust the height of the bridge accordingly. 

5.Test the system: Test the system by increasing the water level and making sure that the bridge adjusts its height automatically.The basic idea is that the moisture sensor will detect when the water level increases, and the Arduino will control the servo motor to adjust the height of the bridge. As the water level decreases, the bridge will move back down to its original position.Note that the specifics of the project will on the size and of the as well as depend design bridge, the type of servo motor and moisture sensor used. It is also important to consider safety measures, such as 

waterproofing the components to protect them from water damage. 

## CIRCUIT DIAGRAM 

# **WORKING MODEL OF SMART BRIDGE:** 
<img width="775" height="479" alt="Circuit_Diagram" src="https://github.com/user-attachments/assets/377cb8f6-debc-4229-8fe9-db8444e682cb" />

## CODE : 

```
#include<Servo.h>
```

**==> picture [452 x 37] intentionally omitted <==**

```
#include<Servo.h>
```

**==> picture [452 x 37] intentionally omitted <==**

```
Servotap_servo;
```

**==> picture [452 x 37] intentionally omitted <==**

```
intsensor_pin=4;
```

```
inttap_servo_pin=5;
```

```
intval;
```

**==> picture [452 x 37] intentionally omitted <==**

```
voidsetup(){
```

```
pinMode(sensor_pin,INPUT);
```

```
tap_servo.attach(tap_servo_pin);
```

**==> picture [452 x 37] intentionally omitted <==**

```
}
```

**==> picture [452 x 37] intentionally omitted <==**

```
voidloop(){
```

```
val=digitalRead(sensor_pin);
Serial.
println(val);
```

**==> picture [452 x 36] intentionally omitted <==**

```
if(val==0)
```

```
{tap_servo.write(0);
}
if(val==1)
```

```
{tap_servo.write(90);
```

```
}
```

```
}
```



## **RESULT:** 

The testing result of the SMART BRIDGE system is shown below. Hardware implementation of overall SMART BRIDGE is in below figures: 

A. Implementation of the setup Initially 

B. When Increased water level is detected by Soil Moisture Sensor.The height of the bridge is adjusted automatically based on the water level detected by the soil moisture sensor. 

This increased height is maintained till the water level is decreased to the normal position. This would adjust the height of the bridge to ensure safe passage for vehicles and pedestrians. This solution 

would provide a more efficient and safer way to deal with changing water levels in bridges. 

<img width="1600" height="1200" alt="pic1" src="https://github.com/user-attachments/assets/9cd3c4af-7688-45b2-a921-9dbbb0ec6555" />

<img width="1488" height="1412" alt="pic2" src="https://github.com/user-attachments/assets/63f76d54-18e1-4931-8835-895dccf743d6" />

## **CONCLUSION** 

An automatic height-adjusting bridge could be built using Arduino, servo motors, and moisture sensors to monitor water levels. When the water level increases, the servo motors would adjust the height of the bridge to ensure safe passage for vehicles and The moisture sensors pedestrians. would continuously monitor the water level, and the Arduino would the data and send process instructions to the servo motors. This solution would provide a more efficient and safer way to deal with changing water levels in bridges. 

In conclusion, an automatic height-adjusting bridge would be a great application of Arduino, servo motors, and moisture sensors. This system would accidents and a help prevent provide safer way for to travel across people bridges, especially during periods of heavy rainfall or flooding. 

# THANK YOU 

