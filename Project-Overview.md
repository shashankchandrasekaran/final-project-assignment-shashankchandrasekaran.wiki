# Overview
The proposed project involves the use of two Raspberry Pi devices to create a home security system. One Raspberry Pi is configured as a socket client and is equipped with a Logitech Camera and a PIR motion sensor. It captures images whenever motion is detected and sends them over TCP to the other Raspberry Pi device, which is set up as a server.

The server Raspberry Pi processes the received image stream using openCV, which involves segmentation and comparison with known faces to determine if the person on the camera is an intruder or not. In case the face is recognized, the system unlocks the door using a solenoid, whereas if the face is not recognized, an LED is turned on to indicate a possible break-in attempt.

Overall, this project aims to improve home security by using advanced image processing techniques to accurately identify potential intruders.

## Goals
* Build custom Linux distribution images for the target Raspberry Pi devices using Buildroot.
* Integrate the PIR sensor with the system to enable successful image capture with a USB camera. 
* Implement image streaming between the client and server using multithreaded socket programming to ensure reliable data transfer.
* Develop image processing and segmentation algorithms using OpenCV to facilitate accurate face recognition.
* Integrate the solenoid for automatic door lock/unlock and LED for indicating possible break-in attempts.

## Motivation
The home security system project using Raspberry Pi devices is an excellent opportunity to learn essential concepts in Embedded Linux projects while also building upon the concepts learned during class.
This project involves building custom Linux distributions using Buildroot, integrating sensors and peripherals with Raspberry Pi devices, implementing socket programming for inter-device communication, and developing computer vision algorithms using OpenCV. Moreover, this project provides an opportunity to implement multithreading and locking concepts for improved system performance, security, and reliability.

## Block Diagram
![Project Block Diagram](https://github.com/shashankchandrasekaran/final-project-assignment-shashankchandrasekaran/blob/main/Project%20Block%20Diagram.jpg)

# Target Build System
The target build system would be Buildroot.

# Hardware Platform
Two Raspberry Pi 3 boards would be utilized. We will procure these boards from the department.
Following additional hardware we would be used:
1) PIR sensor
2) Logitech Camera
3) Solenoid Valve
4) Relay (To drive the solenoid)
5) LED

# Open Source Projects Used
* [OpenCV](https://opencv.org/)
* [Node-RED](https://nodered.org/)
* https://www.stefanocottafavi.com/raspberry_buildroot_xcompile/
* https://core-electronics.com.au/guides/face-identify-raspberry-pi/

# Previously Discussed Content
* Socket Programming from assignment 6
* Custom Linux Image build using Buildroot 

# New Content
* Deploying actual Linux image into Raspberry Pi
* Interfacing Camera through USB
* Integrating PIR sensor, Solenoid and LED through GPIO pins
* Implementing image processing and face recognition algorithms using OpenCV

# Shared Material
N/A

# Source Code Organization

Buildroot Repository will be hosted at https://github.com/cu-ecen-aeld/final-project-shashankchandrasekaran.git

Application code will be hosted in in a repository at https://github.com/cu-ecen-aeld/final-project-harshberiwal.git

# Group Overview

## Team project members:
* Shashank Chandrasekaran (shch3704@colorado.edu)
  * Buildroot Setup on Raspberry Pi
  * Socket Client implementation
  * Image processing at server
  * Interfacing PIR sensor

* Harsh Arun Beriwal (habe1910@colorado.edu)
  * Camera Interfacing
  * Socket Server implementation
  * Facial Recognition using OpenCV at server
  * Solenoid and LED integration with Pi

# Schedule Page
The project schedule can be found [here](https://github.com/users/shashankchandrasekaran/projects/2)
