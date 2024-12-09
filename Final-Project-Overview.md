# ECEN5713 Final Project Overview - Remote LED

This page details the overview for my final project for ECEN5713, a remote LED control service.

## Motivation

Many systems need to report their status to users, often to diagnose issues and provide for prompt fixes to issues.  However, not all systems are readily accessible to present a status.  Embedded systems in particular are often stationed remotely and could have strict hardware requirements; power and location requirements may prevent many forms of remote logging.  However, most systems contain data connections to the outside world, and such connections could be used to communicate status to the outside world.

## Overview

This project seeks to add a remote RGB LED control service.  This allows remote systems to send network traffic to control a remote LED interface, which can be used to represent system status from a distance.  This system will use the Linux operating system to host application/networking code as well as the LED control capability.

### Architecture and Dataflow

![System Block Diagram](ECEN5713_SystemBlockDiagram.png)

From the System Block Diagram, we can see the architecture and dataflow for the system.  External clients send network data to the Raspberry Pi board, the data is parsed into LED commands by the userspace application, and the commands are handled by a kernel module that dispatches PWM commands to the LED.

## Build System

This project will use the Yocto build system (v5.0, Scarthgap) to create the image for the hardware target.  The build system may also make use of the QEMU emulation system for testing.

## Hardware Platform

This project will use the Raspbarry Pi 3B hardware platform.  In practice, it may be more appropriate to use an equivalent board to something like the Raspberry Pi Zero (removing unneeded hardware interfaces, reducing costs).

Due to hardware restrictions on this platform (needing 3 PWM channels but only having a single 2-channel PWM peripheral), PWM will be emulated using kernel timing on GPIO directly.

## Open Source Projects Usage

The main open source projects used in this design are the Yocto build system default components and the Linux kernel.  Other drivers used (network drivers, hardware communication) are provided via the Linux kernel.  Documentation for the Linux Kernel can be found [here](https://kernel.org/).

The [dropbear](https://matt.ucc.asn.au/dropbear/dropbear.html) package is also used to provide a debug interface to the design.  It does not suppoprt project functionality.

## Previous Course Content Usage

This project will demonstrate the following course content:

* Use of the Yocto build system
* Developing a Linux userspace application
* Creating a userspace network connection in Linux
* Creation of a Linux kernel module
* Linux file handling
* Linux kernel timer usage

This project does not use previous course assignments; it seeks to create these components from-scratch.

## New Content Usage

This project will extend the course content in the following ways:

* Use of a hardware platform - deploying the project to a Raspberry Pi board
* Use of hardware peripherals in kernelspace - use of the GPIO within a kernel module

## Shared Material

This project idea comes from a previous semester (ECEN5823), where I implemented a similar project using a baremetal SiLabs chip with a Bluetooth stack.  While the overall idea for this project is the same, the software and hardware stack is completely different, allowing for the ability to exercise the content learned in ECEN5713.

## Project Structure

All project files, including the application source and build system, are available [here](https://github.com/cu-ecen-aeld/final-project-bennowotny).  The associated [wiki](https://github.com/cu-ecen-aeld/final-project-bennowotny/wiki) links to the project documentation (including this proposal).

## Group Overview

All work in this project will be completed by me, Ben Nowotny (bennowotny).

## Schedule Page

The schedule for the project is available [here](https://github.com/users/bennowotny/projects/2).

## Future Work

The project is implemented as-specified.  There is no future work.
