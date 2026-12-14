---
title:  Party Hat
layout: default
parent: Team 2026
grand_parent: Student Projects
---

##  Party Hat

by Huzaifa and Louise

Project Image             |  In Action
:-------------------------:|:-------------------------:
<img src="media/partyhat.JPG" alt="drawing" width="365"/>  |   <video width="365" controls><source src="media/partyhat.MOV" type="video/mp4"></video>


What is a party with the lights on? This party hat is the ultimate game-changer and crowd-pleaser. Walk into your party wearing this hat, and its blinking lights will bring the party to life. When the lights go off, that's when the party hat truly shines! The moment the lights come back on, the party hat switches off.
### Arduino Code


```c++
int myPhotoresistor = A0;
int myLed = 8; // 5 LED are connected to Pin 8

void setup()
{
  Serial.begin(9600);
  pinMode(myLed,OUTPUT); 
}

void loop()
{
  int lightValue = analogRead(myPhotoresistor);
  
  if(lightValue<300) {
  digitalWrite(myLed,HIGH); 
 delay(200);
 digitalWrite(myLed,LOW);
 delay(200);; 
  }
  else{
  digitalWrite(myLed,LOW); 
  }
  
  Serial.println(lightValue); 
}

```