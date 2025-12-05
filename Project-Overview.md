# Project Overview
### Raspberry Pi 5 Smart Environment & Presence Monitor

## Project Goals & Motivation

This project implements a small embedded Linux system running on a Raspberry Pi 5 that monitors proximity-based presence detection and optionally environmental data (temperature/humidity if a BME280 sensor is attached).
The system logs timestamped sensor readings into a custom kernel char device and exposes the data through:

- A multithreaded userspace sensor daemon
- A network server extending the aesdsocket assignment

The Pi can control an output device (virtual LED or GPIO-connected LED/relay) using two modes:
- Auto Mode: Output toggles automatically when presence is detected
- Manual Mode: User toggles output via socket commands

The project demonstrates integration of Buildroot, kernel modules, char devices, multithreaded daemons, signals, networking. It extends and unifies concepts from multiple course assignments.

## Architecture diagram

```mermaid
flowchart TD

    subgraph CLIENT["Development Machine (TCP Client)"]
        C1["nc / custom TCP client<br/>Sends text commands"]
    end

    subgraph PI["Raspberry Pi 5 (Buildroot)"]
        subgraph S["aesdsocket Server"]
            S1["Listens on TCP port 9000"]
            S2["Parses commands:<br/>GET MODE / SET MODE<br/>SET OUTPUT<br/>GET LAST N"]
            S3["Shared state:<br/>mode (AUTO/MANUAL)<br/>output (ON/OFF)"]
            S4["Reads from /dev/envchar<br/>for GET LAST N"]
        end

        subgraph D["sensor_daemon"]
            D1["Simulated presence signal<br/>(toggles 0/1)"]
            D2["Generates timestamp + seq"]
            D3["Appends lines to /dev/envchar"]
        end

        subgraph K["envchar Kernel Module"]
            K1["Character device driver"]
            K2["Device node: /dev/envchar"]
            K3["Stores log data in kernel buffer"]
        end

        OS["Buildroot Linux<br/>Dropbear SSH, rootfs_overlay"]
    end

    C1 -->|"TCP port 9000"| S1
    S4 -->|"read() lines"| K2
    D3 -->|"write() lines"| K2
    D3 --> D1
    D3 --> D2

    K2 --> K3
    PI --> OS

```

## Target Build System
Build System: **Buildroot**
This project uses a Buildroot external tree to build the entire Raspberry Pi 5 Linux image, including:

- Kernel configuration & Raspberry Pi firmware
- The envchar kernel module
- Userspace sensor daemon
- Enhanced aesdsocket server

The external tree installs custom init scripts and packages and ensures the entire project can be built reproducibly using:
```
make raspberrypi5_defconfig
make
```

## Hardware Platform
- Raspberry Pi 5 (16 GB)
- Proximity sensor (HC-SR04 ultrasonic)

## Open Source Projects Used

- Buildroot — build system for rootfs, kernel, bootloader
- Linux Kernel GPIO & I2C frameworks
- Standard Raspberry Pi firmware

## Previously Discussed Content
The project incorporates:

- Linux kernel modules
- Character devices & file operations
- Multithreaded userspace daemons
- Signals & graceful termination
- Network socket programming
- Buildroot packaging & external trees
- GPIO & basic hardware interfacing (Simulating sensor)

## New Content

- Using Raspberry Pi 5 GPIO/I2C interfaces for real sensors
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
- GitHub Projects board for team planning

## Team project members:
Solo Project: Andrea Fuggetta responsible for all components:

- Buildroot image
- Kernel module
- Sensor daemon
- TCP server
- Integration & testing

## Future Work

Although the current implementation meets the functional goals of the project, there are several clear extensions that could enhance usability, realism, and robustness in future iterations.

1. Replace Simulated Presence with a Real Sensor (e.g., HC-SR04): right now, sensor_daemon generates a simulated presence signal by toggling 0/1. A natural next step would be to connect a real sensor to the Raspberry Pi 5 and use it as the presence source, for example the HC-SR04 ultrasonic distance sensor.
2. Add a Web UI Dashboard: currently, all interaction is done through a raw TCP client (e.g., nc). A future enhancement would be to provide a user-friendly web dashboard running on the Pi with a small HTTP server (e.g., lighttpd, nginx, or a custom HTTP daemon)
3. Time Synchronization and Real Timestamps: right now, timestamps may default to 1970-01-01 if the Pi does not have a real-time clock or network time configured. 
4. Persistent Storage of Sensor Logs: currently, log data is stored in memory through the envchar kernel module and is not persisted across reboots.
5. Authentication and Access Control: the current system allows unauthenticated TCP connections to control modes and outputs. Future work could add simple pre-shared key or password protocol.

## Schedule Page

- Go to the [Schedule page](https://github.com/cu-ecen-aeld/final-project-afuggetta/wiki/Project-Schedule)
- Go to the project and look at assignments and progress [here](https://github.com/users/afuggetta/projects/2/views/1)