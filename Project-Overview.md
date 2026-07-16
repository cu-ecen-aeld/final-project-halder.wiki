TBD: Fill in all sections below, Writing "N/A" if a section is not applicable to your project.

# **Embedded Linux System Monitoring Appliance on Raspberry Pi Zero W**

# Overview
Develop a custom Embedded Linux system for the Raspberry Pi Zero W using Buildroot. The system boots directly into a monitoring application that collects system metrics through a custom kernel module and exposes them through a lightweight web interface accessible over the local network.

The emphasis is on **Embedded Linux integration**, not web development.

The goal is to get a deeper understanding of embedded development work.

```
                 Raspberry Pi Zero W
                         │
                Buildroot Linux Image
                         │
                Custom Kernel Module
                    (sysmon.ko)
                         │
                    /dev/sysmon
                         │
                 User-space daemon
                 (C or Python)
                         │
          ┌──────────────┴──────────────┐
          │                             │
      Data logging                 HTTP Server
          │                             │
       CSV/SQLite               Laptop/Phone Browser
```

# Target Build System
Buildroot

# Hardware Platform
Raspberry Pi Zero W

# Open Source Projects Used
N/A

# Previously Discussed Content
Assignment content:

- basic Buildroot repository structure will be re-used
- aesdchar driver either re-used partially or as inspiration

# New Content
Not sure at this point.

# Shared Material
N/A

# Source Code Organization
TBD: Modify the content below:

Buildroot repository will be hosted at [default final project repository](https://github.com/cu-ecen-aeld/final-project-halder).

Application code will be hosted in a repository at [personal GitHub]().


# Schedule Page
[to be created]().