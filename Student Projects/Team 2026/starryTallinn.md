---
title:  TähisTallinn (“Starry Tallinn”)
layout: default
parent: Team 2026
grand_parent: Student Projects
---

##  TähisTallinn (“Starry Tallinn”)

by Johanna, Jette and Khushi

Project Image             |  In Action
:-------------------------:|:-------------------------:
<img src="media/TahisTallinn.jpg" alt="drawing" width="365"/>  |   <video width="365" controls><source src="media/TahisTallinn.MOV" type="video/mp4"></video>


November in Estonia is so dark and depressing that one might just lose all will to live. One might say that there is always light at the end of the tunnel, but is it really so, or do the lights belong to an oncoming train?
No, luckily there is no train. But after it gets dark, with TähisTallinn, the City of Tallinn can project different visuals to the walls in the cityscape, shining some light and hope to the hearts of depressed Tallinners.

### Arduino Code

```c++
int myPhotoresistor = A0;
int whiteLed = 8;
int whiteLed2 = 7;

void setup() {
  pinMode(myPhotoresistor, INPUT);
  pinMode(whiteLed, OUTPUT);
  pinMode(whiteLed2, OUTPUT);
  Serial.begin(9600);
}

void loop() {
  int lightvalue = analogRead(myPhotoresistor);
  Serial.println(lightvalue);

  if (lightvalue<200) {
    digitalWrite(whiteLed, HIGH);
    digitalWrite(whiteLed2, HIGH);
  } else {
    digitalWrite(whiteLed, LOW);
    digitalWrite(whiteLed2, LOW);
  }
}

```