# Overview
The proposed project involves the use of two Raspberry Pi devices to create a home security system. One Raspberry Pi is configured as a socket client and is equipped with a Logitech Camera and a PIR motion sensor. It captures images whenever motion is detected and sends them over TCP to the other Raspberry Pi device, which is set up as a server.

The server Raspberry Pi processes the received image stream using openCV, which involves segmentation and comparison with known faces to determine if the person on the camera is an intruder or not. In case the face is recognized, the system unlocks the door using a solenoid, whereas if the face is not recognized, an LED is turned on to indicate a possible break-in attempt.

Overall, this project aims to improve home security by using advanced image processing techniques to accurately identify potential intruders.

## Goals
* Build custom Linux distribution images for the target Raspberry Pi devices using Buildroot.
* Integrate the PIR sensor with the system using UART to enable successful image capture with a USB camera. 
* Implement image streaming between the client and server using multithreaded socket programming to ensure reliable data transfer.
* Develop image processing and segmentation algorithms using OpenCV to facilitate accurate face recognition.
* Integrate the solenoid for automatic door lock/unlock and LED for indicating possible break-in attempts.

## Motivation
The home security system project using Raspberry Pi devices is an excellent opportunity to learn essential concepts in Embedded Linux projects while also building upon the concepts learned during class.
This project involves building custom Linux distributions using Buildroot, integrating sensors and peripherals with Raspberry Pi devices, implementing socket programming for inter-device communication, and developing computer vision algorithms using OpenCV. Moreover, this project provides an opportunity to implement multithreading and locking concepts for improved system performance, security, and reliability.

## Block Diagram
![Project Block Diagram](https://github.com/shashankchandrasekaran/final-project-assignment-shashankchandrasekaran/blob/main/Project%20Block%20Diagram.png)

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
* [openCV](https://opencv.org/)
* [Node-RED](https://nodered.org/)

# Previously Discussed Content
TBD: Mention any content covered in previous assignments, lectures, or book sections you plan to use with the project as a basis. For instance, if you plan to use the aesdsocket or aesdchar componets either partially or completely.

# New Content
TBD: Mention the new content you plan to cover with your assignment, separating between items we've discussed in class already but not included in previous assignments and items we have not yet discussed in class.

# Shared Material
TBD: Detail any portion of the project leveraged from other coursework or using [components from previous semesters](https://github.com/cu-ecen-5013/buildroot-assignments-base/wiki) by yourself or others.

# Source Code Organization
TBD: Modify the content below:

Buildroot or Yocto Repository will be hosted at [TBD]

ApplicationX code will be hosted in in a repository at [TBD]

We request X additional repositories for application Y and Z.

# Group Overview
TBD: Fill in this section for group projects, delete it for individual projects

## Team project members:

TBD: list members.  List high level role in the project for each member

# Schedule Page
TBD: Include link to shared schedule wiki page below.
