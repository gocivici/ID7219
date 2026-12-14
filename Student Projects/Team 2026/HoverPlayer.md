---
title:  HoverPlayer
layout: default
parent: Team 2026
grand_parent: Student Projects
---

## HoverPlayer

by Ibrahim Rizwan Ahmed & Mihkel Mariusz Jezierski

Project Image             |  In Action
:-------------------------:|:-------------------------:
<img src="media/hover.png" alt="drawing" width="365"/>  |   <video width="365" controls><source src="" type="video/mp4"></video>

HoverPlayer is a modern vinyl player, that uses two analog photoresistors to detect a hand hovering over them, and reacts accordingly. Initially we tried to use a waving motion and reading the difference between the two sensors to perform actions (such as waving left -> right = skip track), however it was very unreliable so we instead used the photoresistors to detect a static hovering action over them. Hovering over one sensor leads to play/pause of music. While the music is paused, the servo motor moves the arm out of the way. As soon as music resumes, the arm moves back to the playing position. The second sensor is used to skip to the next track. The music is played using the DFPlayer Mini module connected to the Arduino Uno. 

### Arduino Code


```c++
#include "SoftwareSerial.h"
#include <Servo.h>

// MP3 module pin 10 and 11
SoftwareSerial mp3Serial(10, 11);

// Servo motor pin 9 (signal wire to 9, red to 5V, brownto GND)
Servo musicServo;
int servoPin = 9;

// Buttons (not implemented in proto)
int nextButton = 2;
int playPauseButton = 3;

// Photoresistors
int myPhotoresistor1 = A0; // Play / Pause
int myPhotoresistor2 = A1; // Next track
int darkThreshold = 300;   // Lower number is darker

bool playing = true;

void setup() {
  pinMode(myPhotoresistor1, INPUT);
  pinMode(myPhotoresistor2, INPUT);

  pinMode(nextButton, INPUT_PULLUP);
  pinMode(playPauseButton, INPUT_PULLUP);

  musicServo.attach(servoPin);
  musicServo.write(90); // Start servo at 90 degrees

  mp3Serial.begin(9600);
  delay(1000); // Wait for the MP3 module to boot up

  sendCommand(0x3F, 0, 0); // Start up the MP3 module
  delay(500);

  setVolume(20); // Volume 0 to 20
  delay(500);

  playFirstTrack();
  delay(500);
}

void loop() {
  int light1 = analogRead(myPhotoresistor1);
  int light2 = analogRead(myPhotoresistor2);

  // 1. Play / Pause using Photoresistor 1 OR Button 3
  if (light1 < darkThreshold || digitalRead(playPauseButton) == LOW) {
    if (playing == true) {
      pauseMusicWithServo();
    } else {
      playMusicWithServo();
    }
    delay(600); // Pause so covering the sensor once does not toggle twice
  }

  // 2. Skip to Next Track using Photoresistor 2 OR Button 2
  if (light2 < darkThreshold || digitalRead(nextButton) == LOW) {
    nextTrack();
    playing = true;
    delay(600); // Pause so covering the sensor once does not skip multiple songs
  }
}

// Moves servo to 45, waits 2 seconds, then resumes music
void playMusicWithServo() {
  musicServo.write(45);
  delay(2000); // Wait 2 seconds before music starts
  resumeTrack();
  playing = true;
}

// Moves servo to 90 and pauses music
void pauseMusicWithServo() {
  musicServo.write(90);
  pauseTrack();
  playing = false;
}

void playFirstTrack() {
  musicServo.write(45);
  delay(2000); // Wait 2 seconds before first song starts
  sendCommand(0x11, 0, 1);
  playing = true;
}

void pauseTrack() {
  sendCommand(0x0E, 0, 0);
}

void resumeTrack() {
  sendCommand(0x0D, 0, 1);
}

void nextTrack() {
  sendCommand(0x01, 0, 1);
}

void setVolume(int volume) {
  sendCommand(0x06, 0, volume);
}

// this snippet was taken from DFPlayer documentation
void sendCommand(byte command, byte param1, byte param2) {
  word checksum = -(0xFF + 0x06 + command + 0x00 + param1 + param2);

  byte packet[10] = {
    0x7E,               // Start byte
    0xFF,               // Version
    0x06,               // Length
    command,            // What to do (play, pause, next, etc.)
    0x00,               // No feedback needed
    param1,             // Extra info 1
    param2,             // Extra info 2
    highByte(checksum), // Checksum high byte
    lowByte(checksum),  // Checksum low byte
    0xEF                // End byte
  };

  for (int i = 0; i < 10; i++) {
    mp3Serial.write(packet[i]);
  }
}

```
