# Overview
This project is for running CP/M on a Raspberry Pi.

# Target Build System
The project is built with Buildroot.

# Project Goals
* Learn more about Linux and how to use it
* Create kernel drivers
* Work with Buildroot
* Learn to read source code written by other people

# Diagram
<img width="351" height="361" alt="Coursera Embedded Linux Final Project drawio" src="https://github.com/user-attachments/assets/4e3232e0-2a09-4798-b761-8bd6e6af0ae3" />

# Hardware Platform
This project is built for Raspberry Pi Zero.
For this project I will use a TFTLCD SPI display (3.5 inch KeDei 6.2).
They keyboard will be an XT keyboard, for which there will be some voltage converting circuitry.

# Open Source Projects Used
I would like to use CCP/M-86 the source code of which I keep in the following repository: https://gitlab.com/ccpm-86/ccpm.
As emulator I intend using something minimalistic such [8086tiny](https://github.com/adriancable/8086tiny).

# Previously Discussed Content
I will use Buildroot, which was used in previous assignments.

# New Content
* display driver: https://github.com/naens/kedei62
* keyboard driver: https://github.com/naens/xt-gpio
* minimize disk space
* decrease boot time

# Shared Material
I plan using and adapting my [CCP/M-86 QEMU build project](https://gitlab.com/ccpm-86/ccpm).

# Source Code Organization
The source code will be here: https://github.com/naens/coursera-embedded-final-project.

## Project members
* Andrei Nesterov: coding

# Schedule Page
[Project Schedule](https://github.com/users/naens/projects/1/views/1?visibleFields=%5B%22Title%22%2C%22Assignees%22%2C%22Status%22%2C255713662%5D&groupedBy%5BcolumnId%5D=255713662)

# Video Page
[[Link](https://github.com/naens/coursera-embedded-final-project/wiki/Andrei-Final-Project-Video)](https://github.com/naens/coursera-embedded-final-project/wiki/Andrei-Final-Project-Video)