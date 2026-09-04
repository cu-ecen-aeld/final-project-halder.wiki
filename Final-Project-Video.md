# **TBD**

# Overview

This page provide's an overview of halder's contribution to the AESD Final Project _System Monitoring App_.

# Video Outline
See <TODO: insert link to video>

The video demonstrates:
* Setup of widget X
* Connect to widget X using widget Y
* Show feature Z of Widget X

## Challenges
My most difficult challenge when implementing this project were:
* Getting Networking and WiFi to work on Pi
* Gathering WiFi data -> turned out to be complicated and just a wrapper around existing broadcom-specific driver -> ditched idea
* time synchronization on Pi (always 1970) -> needs NTP -> needs sync before sysmond start
* improving my knowledge of C hands-on

## Lessons Learned
The most important topics I learned from this project were:
* Really understood driver development from course with this easier project (with how AESD char driver works, some of the kernel callbacks really didnt click for me, especially `ioctl`)
* Tinkering with the Pi (great!)
* C programming (user space and kernel space) (great!)
* Flask
* better understanding of buildroot vs. assignments