---
title:  Computer Gods will tell you the TRUTH
layout: default
parent: Team 2026
grand_parent: Student Projects
---

##  Computer Gods will tell you the TRUTH

By Maria and Anastasiia

Project Image             |  In Action
:-------------------------:|:-------------------------:
<img src="media/gods.jpg" alt="drawing" width="365"/>  |   <video width="365" controls><source src="media/gods.MOV" type="video/mp4"></video>


We have discovered a portal to communicate with the Computer Gods. Ask the Computer Gods any yes/no question, then open the portal: the Computer Gods will then tell you the TRUTH.

### Arduino Code


```c++
int myPhotoresistor = A0;
#include <Servo.h> 
Servo myservo;  
int pos = 0;    
void setup()
{
  Serial.begin(9600);
  myservo.attach(9);
 
}
void loop () 
{
  int lightValue = analogRead(myPhotoresistor); 
  if(lightValue>100){
    long randomNumber = random(0,3);
    if(randomNumber == 2) {
      myservo.write(0);
      delay(3000);
    }
    else {
      myservo.write(180);
      delay(3000);
      }
  }
  else{
    myservo.write(90);
  }
}


```