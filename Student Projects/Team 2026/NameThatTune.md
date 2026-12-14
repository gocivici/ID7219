---
title: Name that TUNE!
layout: default
parent: Team 2026
grand_parent: Student Projects
---

##  Name that TUNE!

By Takuma & Edoardo

Project Image             |  In Action
:-------------------------:|:-------------------------:
<img src="media/tune.png" alt="drawing" width="365"/>  |   <video width="365" controls><source src="media/Name_that_Tune_low.mov" type="video/mp4"></video>


The only constraint of this project was to use light as the input.
Our initial idea was to build a jukebox that plays different songs
through a buzzer. Inserting a card of a different thickness and
color would make the sensor pick up a different light value,
which would trigger the song the user wanted to hear.

However, given the limited time and the buzzer's inability to
reproduce high-quality sound, the concept evolved. What
started as a jukebox became a game: the player has to guess
the song the buzzer is playing after a card has been placed on
top of the device.

The core idea of using cards of different colors stayed, but we
made it easier to play and to implement. The sensor reads a
different light value depending on the color of the card, and
each value triggers a different song.

To win, the player needs to guess all 3 songs. Once they've
made a guess, the card is picked up and flipped over, revealing
the actual title and showing whether the answer was right or
wrong.

The game is called "Name that TUNE: Movie Edition" because
the three songs we chose are the main themes of famous
movies.

### Arduino Code


```c++
int myPhotoresistor = A0;
int buzzer = 7;

void setup() {
Serial.begin(9600);
pinMode(buzzer, OUTPUT);
}
void loop() {
int Light = analogRead(myPhotoresistor);
int lightvalue = analogRead(myPhotoresistor);
Serial.println(lightvalue); // to see the value of light in serial monitor and understand how it change with different colors
if(Light <= 500)
{
delay(3000); // to wait the light to get stable
Light = analogRead(myPhotoresistor); // read again the sensor value
}

// Star wars theme
if(Light > 200 && Light <= 229)
{
// Imperial March - Part 1
tone(buzzer, 440); delay(332); noTone(buzzer); delay(84);

tone(buzzer, 349); delay(249); noTone(buzzer); delay(63);
tone(buzzer, 523); delay(83); noTone(buzzer); delay(21);
tone(buzzer, 440); delay(332); noTone(buzzer); delay(84);
tone(buzzer, 349); delay(249); noTone(buzzer); delay(63);
tone(buzzer, 523); delay(83); noTone(buzzer); delay(21);
tone(buzzer, 440); delay(666); noTone(buzzer); delay(167);

// Part 2
tone(buzzer, 659); delay(332); noTone(buzzer); delay(84);

tone(buzzer, 698); delay(249); noTone(buzzer); delay(63);
tone(buzzer, 523); delay(83); noTone(buzzer); delay(21);
tone(buzzer, 440); delay(332); noTone(buzzer); delay(84);
tone(buzzer, 349); delay(249); noTone(buzzer); delay(63);
tone(buzzer, 523); delay(83); noTone(buzzer); delay(21);
tone(buzzer, 440); delay(666); noTone(buzzer); delay(167);

// Part 3
tone(buzzer, 880); delay(332); noTone(buzzer); delay(84);
tone(buzzer, 440); delay(249); noTone(buzzer); delay(63);
tone(buzzer, 440); delay(83); noTone(buzzer); delay(21);
tone(buzzer, 880); delay(332); noTone(buzzer); delay(84);
tone(buzzer, 831); delay(249); noTone(buzzer); delay(63);
tone(buzzer, 784); delay(83); noTone(buzzer); delay(21);
tone(buzzer, 622); delay(83); noTone(buzzer); delay(21);
tone(buzzer, 587); delay(83); noTone(buzzer); delay(21);
tone(buzzer, 622); delay(166); noTone(buzzer); delay(42);
delay(208);
tone(buzzer, 440); delay(166); noTone(buzzer); delay(42);
tone(buzzer, 622); delay(332); noTone(buzzer); delay(84);
tone(buzzer, 587); delay(249); noTone(buzzer); delay(63);
tone(buzzer, 554); delay(83); noTone(buzzer); delay(21);

// Part 4
tone(buzzer, 523); delay(83); noTone(buzzer); delay(21);
tone(buzzer, 494); delay(83); noTone(buzzer); delay(21);
tone(buzzer, 523); delay(83); noTone(buzzer); delay(21);
delay(208);
tone(buzzer, 349); delay(166); noTone(buzzer); delay(42);
tone(buzzer, 415); delay(332); noTone(buzzer); delay(84);
tone(buzzer, 349); delay(249); noTone(buzzer); delay(63);
tone(buzzer, 440); delay(124); noTone(buzzer); delay(32);
tone(buzzer, 523); delay(332); noTone(buzzer); delay(84);
tone(buzzer, 440); delay(249); noTone(buzzer); delay(63);
tone(buzzer, 523); delay(83); noTone(buzzer); delay(21);
tone(buzzer, 659); delay(666); noTone(buzzer); delay(167);

// Part 5
tone(buzzer, 880); delay(332); noTone(buzzer); delay(84);
tone(buzzer, 440); delay(249); noTone(buzzer); delay(63);
tone(buzzer, 440); delay(83); noTone(buzzer); delay(21);
tone(buzzer, 880); delay(332); noTone(buzzer); delay(84);
tone(buzzer, 831); delay(249); noTone(buzzer); delay(63);
tone(buzzer, 784); delay(83); noTone(buzzer); delay(21);
tone(buzzer, 622); delay(83); noTone(buzzer); delay(21);
tone(buzzer, 587); delay(83); noTone(buzzer); delay(21);
tone(buzzer, 622); delay(166); noTone(buzzer); delay(42);
delay(208);
tone(buzzer, 440); delay(166); noTone(buzzer); delay(42);
tone(buzzer, 622); delay(332); noTone(buzzer); delay(84);
tone(buzzer, 587); delay(249); noTone(buzzer); delay(63);
tone(buzzer, 554); delay(83); noTone(buzzer); delay(21);

// Part 6 - Ending
tone(buzzer, 523); delay(83); noTone(buzzer); delay(21);
tone(buzzer, 494); delay(83); noTone(buzzer); delay(21);
tone(buzzer, 523); delay(83); noTone(buzzer); delay(21);
delay(208);
tone(buzzer, 349); delay(166); noTone(buzzer); delay(42);
tone(buzzer, 415); delay(332); noTone(buzzer); delay(84);
tone(buzzer, 349); delay(249); noTone(buzzer); delay(63);
tone(buzzer, 440); delay(124); noTone(buzzer); delay(32);
tone(buzzer, 440); delay(332); noTone(buzzer); delay(84);
tone(buzzer, 349); delay(249); noTone(buzzer); delay(63);
tone(buzzer, 523); delay(83); noTone(buzzer); delay(21);
tone(buzzer, 440); delay(666); noTone(buzzer); delay(167);
}

// Jurassic Park
if(Light > 160 && Light <= 195)
{
// Jurassic Park - Main Theme
// Part 1
tone(buzzer, 466); delay(1485); noTone(buzzer); delay(165);
tone(buzzer, 466); delay(247); noTone(buzzer); delay(28);
tone(buzzer, 440); delay(247); noTone(buzzer); delay(28);
tone(buzzer, 466); delay(1485); noTone(buzzer); delay(165);
tone(buzzer, 466); delay(247); noTone(buzzer); delay(28);
tone(buzzer, 440); delay(247); noTone(buzzer); delay(28);

// Part 2
tone(buzzer, 466); delay(742); noTone(buzzer); delay(83);
tone(buzzer, 523); delay(247); noTone(buzzer); delay(28);
tone(buzzer, 523); delay(742); noTone(buzzer); delay(83);
tone(buzzer, 622); delay(247); noTone(buzzer); delay(28);
tone(buzzer, 622); delay(1485); noTone(buzzer); delay(165);
tone(buzzer, 587); delay(247); noTone(buzzer); delay(28);
tone(buzzer, 466); delay(247); noTone(buzzer); delay(28);

// Part 3
tone(buzzer, 523); delay(742); noTone(buzzer); delay(83);
tone(buzzer, 440); delay(247); noTone(buzzer); delay(28);
tone(buzzer, 349); delay(495); noTone(buzzer); delay(55);
tone(buzzer, 587); delay(247); noTone(buzzer); delay(28);
tone(buzzer, 466); delay(247); noTone(buzzer); delay(28);
tone(buzzer, 523); delay(1485); noTone(buzzer); delay(165);
tone(buzzer, 698); delay(247); noTone(buzzer); delay(28);
tone(buzzer, 466); delay(247); noTone(buzzer); delay(28);

// Part 4 - Ending
tone(buzzer, 622); delay(742); noTone(buzzer); delay(83);
tone(buzzer, 587); delay(247); noTone(buzzer); delay(28);
tone(buzzer, 587); delay(742); noTone(buzzer); delay(83);
tone(buzzer, 523); delay(247); noTone(buzzer); delay(28);
tone(buzzer, 523); delay(990); noTone(buzzer); delay(110);
tone(buzzer, 466); delay(495); noTone(buzzer); delay(55);
tone(buzzer, 440); delay(495); noTone(buzzer); delay(55);
tone(buzzer, 466); delay(1980); noTone(buzzer); delay(220);
}

// Harry potter
if(Light >= 120 && Light <= 150)
{
// Part 1
tone(buzzer, 294); delay(320); noTone(buzzer); delay(80);
tone(buzzer, 392); delay(480); noTone(buzzer); delay(120);
tone(buzzer, 466); delay(160); noTone(buzzer); delay(40);
tone(buzzer, 440); delay(320); noTone(buzzer); delay(80);
tone(buzzer, 392); delay(640); noTone(buzzer); delay(160);
tone(buzzer, 587); delay(320); noTone(buzzer); delay(80);
tone(buzzer, 523); delay(960); noTone(buzzer); delay(240);
tone(buzzer, 440); delay(960); noTone(buzzer); delay(240);
tone(buzzer, 392); delay(480); noTone(buzzer); delay(120);
tone(buzzer, 466); delay(160); noTone(buzzer); delay(40);
tone(buzzer, 440); delay(320); noTone(buzzer); delay(80);
tone(buzzer, 349); delay(640); noTone(buzzer); delay(160);
tone(buzzer, 415); delay(320); noTone(buzzer); delay(80);
tone(buzzer, 294); delay(1920); noTone(buzzer); delay(480);

// Part 2
tone(buzzer, 294); delay(320); noTone(buzzer); delay(80);
tone(buzzer, 392); delay(480); noTone(buzzer); delay(120);
tone(buzzer, 466); delay(160); noTone(buzzer); delay(40);
tone(buzzer, 440); delay(320); noTone(buzzer); delay(80);
tone(buzzer, 392); delay(640); noTone(buzzer); delay(160);
tone(buzzer, 587); delay(320); noTone(buzzer); delay(80);
tone(buzzer, 698); delay(640); noTone(buzzer); delay(160);
tone(buzzer, 659); delay(320); noTone(buzzer); delay(80);
tone(buzzer, 622); delay(640); noTone(buzzer); delay(160);
tone(buzzer, 494); delay(320); noTone(buzzer); delay(80);
tone(buzzer, 622); delay(480); noTone(buzzer); delay(120);
tone(buzzer, 587); delay(160); noTone(buzzer); delay(40);
tone(buzzer, 554); delay(320); noTone(buzzer); delay(80);
tone(buzzer, 277); delay(640); noTone(buzzer); delay(160);
tone(buzzer, 494); delay(320); noTone(buzzer); delay(80);
tone(buzzer, 392); delay(1920); noTone(buzzer); delay(480);
}
}
```