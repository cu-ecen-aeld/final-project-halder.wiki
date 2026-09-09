# Overview

This page provides a demo video of the AESD Final Project _System Monitoring Kernel Module_.

# Video Outline
See [Google Drive Video Demo](https://drive.google.com/file/d/1AKH74tZUlblzqSSR1F1-hJul1Gv-_LoZ/view?usp=sharing)

The video demonstrates:
* Overview of project architecture
* Summary of challenges & lessons learned
* Demo of kernel module output under load

## Challenges
* **Getting networking and WiFi to work on the RPi**\
Understanding and working with buildroot & config outside of what has been covered in classes 1 & 2
* **Gathering WiFi data (and similar system metrics)**\
Realized I would essentially have to write wrappers around existing third party (e.g. Broadcom) kernel modules -> ditched idea since there wouldn't be much learning
* **Time synchronization on RPi**\
For timestamping and file paths I need the current system time instead of unix epoch start (1970-01-01). I had to enable NTP and make sure the sync happens *before* my sysmon-daemon starts
* **C Programming Knowledge**\
Since I had only minimal experience with C programming prior to taking these classes, this was a big challenge and learning for me

## Lessons Learned
* **Better/deeper understanding of topics covered in class**\
Some of the topics, e.g. `ioctl` and the whole ins and outs of buildroot didn't really click for me when we were working on the weekly assignments. Working on it from scratch on my own project really helped me understand the concepts.
* **C programming**\
Improved my experience by writing C programs in user & kernel space (extremely valuable)
* **Tinkering with the RPi** was a lot of fun