## Overview

This page provides an overview of Andrea Fuggetta's contribution to the AESD Final Project

## Video Outline

### VIDEO [LINK](https://drive.google.com/file/d/1xRhtpD5lyKv-yersAUm4MV2UJ87TyLOT/view?usp=drive_link)
### 1. Buildroot Setup
- Toolchain configuration  
- Adding custom packages  
- Systemd service integration  

### 2. Running `aesdsocket`
- Launch on boot  
- Verify `/dev/aesdchar`  
- Network connection using `nc`  

### 3. Demonstrating Character Device Behavior
- Writes forwarded to the device  
- Reads return full circular buffer  
- IOCTL (`AESDCHAR_IOCSEEKTO`) demonstration  

### 4. Debugging & Logs
- Syslog output  
- Kernel printk tracing  
- Verifying thread synchronization  

## Challenges

1. Ensuring thread-safe access to kernel-space resources  
2. Implementing the circular buffer and offset lookup correctly  
3. Debugging kernel NULL pointer dereferences  
4. Buildroot packaging and installation  
5. Adding IOCTL support without breaking read/write paths  

## Lessons Learned

1. Communication between user-space apps and kernel drivers  
2. Kernel debugging using printk & syslog  
3. Buildroot customization and package creation  
4. Concurrency management in multi-threaded applications  
5. Device driver design and testing  

## Related Links
- [Project Overview Wiki](https://github.com/cu-ecen-aeld/final-project-afuggetta/wiki/Project-Overview)  
