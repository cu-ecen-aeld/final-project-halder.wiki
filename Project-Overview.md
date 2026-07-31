# **Embedded Linux System Monitoring Appliance on Raspberry Pi 4 Model B**

# Overview
Develop a custom Embedded Linux system for the Raspberry Pi 4 Model B using Buildroot. The system boots directly into a monitoring application that collects system metrics through a custom kernel module and exposes them through a lightweight web interface accessible over the local network.

The emphasis is on **Embedded Linux integration**, not web development.

The goal is to get a deeper understanding of embedded development work.

```
                Raspberry Pi 4 Model B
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
Raspberry Pi 4 Model B

# Open Source Projects Used
- [Linux Kernel](https://www.kernel.org/)
- [Buildroot](https://buildroot.org/)

# Previously Discussed Content
Assignment content:

- basic Buildroot repository structure will be re-used
- aesdchar driver either re-used partially or as inspiration

# New Content
Not sure at this point.

# Shared Material
N/A

# Source Code Organization
Buildroot repository will be hosted at [default final project repository](https://github.com/cu-ecen-aeld/final-project-halder).

Application code will be hosted in a repository at [personal GitHub]().


# Schedule Page
[Final Project Agile Schedule](https://github.com/users/halder/projects/2/views/1?visibleFields=%5B%22Title%22%2C%22Assignees%22%2C%22Status%22%2C369428154%5D&groupedBy%5BcolumnId%5D=369428154).