# Overview
The proposed project involves the use of two Raspberry Pi devices to create a home security system. One Raspberry Pi is configured as a socket client and is equipped with a Logitech Camera and a PIR motion sensor. It captures images whenever motion is detected and sends them over TCP to the other Raspberry Pi device, which is set up as a server.

The server Raspberry Pi processes the received image stream using openCV, which involves segmentation and comparison with known faces to determine if the person on the camera is an intruder or not. In case the face is recognized, the system unlocks the door using a solenoid, whereas if the face is not recognized, an LED is turned on to indicate a possible break-in attempt.

Overall, this project aims to improve home security by using advanced image processing techniques to accurately identify potential intruders.

## Goals
* hi

## Motivation

## Block Diagram

# Target Build System
TBD: Mention whether you plan to use buildroot or Yocto.

# Hardware Platform
TBD: Mention hardware platform you plan to use.  Include additional detail about how you plan to support with your build platform, including links to relevant documentation, if not in the list of currently [Supported Hardware](https://github.com/cu-ecen-aeld/aesd-assignments/wiki/Supported-Hardware-Platforms).

TBD: Mention the number and type of boards you would like to borrow from the department for your project or if you plan to source the hardware yourself.

# Open Source Projects Used
TBD: Mention any open source project content you intend to use with the project, beyond the base platform buildroot/yocto packages already used in assignments.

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
