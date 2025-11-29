# Project Overview
### Raspberry Pi 5 Smart Environment & Presence Monitor

## Project Goals & Motivation

This project implements a small embedded Linux system running on a Raspberry Pi 5 that monitors proximity-based presence detection and optionally environmental data (temperature/humidity if a BME280 sensor is attached).
The system logs timestamped sensor readings into a custom kernel char device and exposes the data through:

- A multithreaded userspace sensor daemon
- A network server extending the aesdsocket assignment
- A lightweight web UI served from the Pi

The Pi can control an output device (virtual LED or GPIO-connected LED/relay) using two modes:
- Auto Mode: Output toggles automatically when presence is detected
- Manual Mode: User toggles output via socket commands or the web UI

The project demonstrates integration of Buildroot, kernel modules, char devices, multithreaded daemons, signals, networking, and simple web interfaces. It extends and unifies concepts from multiple course assignments.

## Architecture diagram

```
              +---------------------------------------------+
              |               Raspberry Pi 5                |
              |---------------------------------------------|
              |                                             |
              |  +------------------+    +---------------+  |
              |  | Sensor Daemon    |    | TCP Server    |  |
              |  | (userspace C)    |    | aesdsocket++  |  |
              |  +--------+---------+    +-------+-------+  |
              |           |                       |         |
              |    writes |                reads/writes     |
              |           v                       |         |
              |   +---------------------+   +-----v-------+ |
              |   | /dev/envchar        |   | Web UI      | |
              |   | (kernel module w/   |   | (CGI/HTTP)  | |
              |   | circular buffer)    |   +-------------+ |
              |   +---------------------+                   |
              |                 |                           |
              +-----------------+---------------------------+
                                |
                    I2C/GPIO    |
        +-----------------------+---------------------------+

   +-----------+                                  +----------------+
   | Proximity |  --> PIR or HC-SR04              | LED / Relay   |
   |  Sensor   |      detects presence            | GPIO Output   |
   +-----------+                                  +----------------+
```

## Target Build System
Build System: **Buildroot**
This project uses a Buildroot external tree to build the entire Raspberry Pi 5 Linux image, including:

- Kernel configuration & Raspberry Pi firmware
- The envchar kernel module
- Userspace sensor daemon
- Enhanced aesdsocket server
- Minimal packaged web interface

The external tree installs custom init scripts and packages and ensures the entire project can be built reproducibly using:
```
make raspberrypi5_defconfig
make
```

## Hardware Platform
- Raspberry Pi 5 (16 GB)
- Proximity sensor (PIR or HC-SR04 ultrasonic)
- Optional temperature/humidity sensor (BME280) — not required
- Optional LED or relay module (for output control)

If using sensors outside the official Buildroot support, device-tree overlays or simple GPIO/I2C drivers will be used (links will be added as needed).

## Open Source Projects Used

- Buildroot — build system for rootfs, kernel, bootloader
- Linux Kernel GPIO & I2C frameworks
- busybox httpd or lighttpd for serving the web UI
- Standard Raspberry Pi firmware
- Optional: bme280 kernel driver if sensor used

## Previously Discussed Content
The project incorporates:

- Linux kernel modules
- Character devices & file operations
- Multithreaded userspace daemons
- Signals & graceful termination
- Network socket programming
- Buildroot packaging & external trees
- GPIO & basic hardware interfacing
- Embedded web interfaces

## New Content

- Using Raspberry Pi 5 GPIO/I2C interfaces for real sensors
- Building a minimal web dashboard
- Auto-control logic (state machines + sensor-driven behavior)
- Device-tree configuration for external sensors (if needed)

## Shared Material
This project directly incorporates and extends previous course work:

- aesdsocket (Networking Assignment)
    - The TCP server is extended to support commands:
        - GET LAST N
        - SET MODE AUTO
        - SET MODE MANUAL
        - SET OUTPUT ON/OFF

- aesdchar / Circular Buffer Device (Char Driver Assignment)
    - New device: /dev/envchar
    - Implements a timestamped entry buffer storing sensor readings
    - Reuses patterns of the circular buffer implementation

- Buildroot External Tree Assignments
    - Full external tree is reused and adapted for Raspberry Pi 5

## Source Code Organization

This repo:

- Project Overview wiki
- Schedule wiki
- Buildroot external tree (br-external/)
- Kernel module
- Buildroot package definitions
- Init scripts

Secondary Public Repository (link TBD)

- Userspace application code
- sensor daemon
- enhanced aesdsocket server
- web UI (HTML/CGI)
- GitHub Projects board for team planning

## Team project members:
Solo Project: Andrea Fuggetta responsible for all components:

- Buildroot image
- Kernel module
- Sensor daemon
- TCP server
- Web UI
- Integration & testing

## Schedule Page

- Go to the [Schedule page](https://github.com/cu-ecen-aeld/final-project-afuggetta/wiki/Project-Schedule)
- Go to the project and look at assignments and progress [here](https://github.com/users/afuggetta/projects/2/views/1)