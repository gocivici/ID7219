---
title:  “O” - An Anti-Interaction Kinetic Sculpture
layout: default
parent: Team 2026
grand_parent: Student Projects
---

## “O” - An Anti-Interaction Kinetic Sculpture

by Melissa Anne Svenningsen and Simge Nur Yildiz

Project Image             |  In Action
:-------------------------:|:-------------------------:
<img src="media/o.JPG" alt="drawing" width="365"/>  |   <video width="365" controls><source src="media/o.MOV" type="video/mp4"></video>

The concept stems from Samuel Beckett`s "Film" with Buster Keaton. The main point of the film was 'Esse est percipi" (To be is to be perceived). O refuses to let anyone see its actual physical body and the viewer only gets a flattened version of it. However, no matter how hard you try, you can never completely escape perception (Translucent paper screen).

The viewer is forced to interact with the object just to experience being rejected by it.

“Peeking and getting caught” 

When the flashlight hits the sensor, O slams sideways. After 2 seconds, while the light is still shining, it slowly and cautiously creeps back to peek if the coast is clear, realizes light is still on and it immediately slams back sideways in panic.

### Arduino Code


```c++
#include <Servo.h> // include Servo library


Servo myservo;  // create servo object to control a servo

// twelve servo objects can be created on most boards

int myPhotoresistor = A0;



void setup() {

 myservo.attach(9);  // attaches the servo on pin 9 to the servo object

 Serial.begin(9600);


}


void loop()

{

 int lightValue = analogRead(myPhotoresistor); // assign sensor value to variable

  if(lightValue>500) {  //when light shines, motor turns around

 myservo.write(10);

 delay(1);

 myservo.write(20);

 delay(1);

 myservo.write(30);

 delay(1);

 myservo.write(40);

 delay(1);

 myservo.write(50);

 delay(1);

 myservo.write(60);

 delay(1);

 myservo.write(70);

 delay(1);

 myservo.write(80);

 delay(1);

 myservo.write(90);

 delay(1);

 myservo.write(100);

 delay(1);

 myservo.write(110);

 delay(1);

 myservo.write(120);

 delay(1);

 myservo.write(130);

 delay(1);

 myservo.write(140);

 delay(1);

 myservo.write(150);

 delay(1);

 myservo.write(160);

 delay(1);

 myservo.write(170);

 delay(1);

 myservo.write(180);

   delay(2000); //waits 2 seconds then slowlyyyy and cautiously peeks to see if coast is clear

 myservo.write(170);

   delay(20);

   myservo.write(160);

   delay(20);

   myservo.write(150);

   delay(100);

   myservo.write(130);

   delay(100);

   myservo.write(120);

   delay(100);

   myservo.write(100);

   delay(100);

   myservo.write(90);

   delay(100);

   myservo.write(70);

   delay(100);

   myservo.write(50);

   delay(100);

  

  myservo.write(180); //turns back away

 }

 else{

 myservo.write(0); //Turn back around to front if no light

 }

  Serial.println(lightValue); //print sensor value to console

}

```
