---
title: System folder
permalink: wiki/System_folder/
layout: wiki
---

The system folder (also known as "sysdir") is the path where FreeMiNT
looks for all kernel modules, keyboard table and configuration file.
Basically, it's working directory for the kernel. The [user manual](user_manual "wikilink") describes the logic behind creation of
this system folder. As soon as the system folder is located, being it
either <root drive>/mint or <root drive>/mint/<version>, the kernel will
set environment variable "SYSDIR" which points to this location so you
can use it in your shell scripts.
