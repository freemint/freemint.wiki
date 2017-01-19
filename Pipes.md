---
title: Pipes
permalink: wiki/Pipes/
layout: wiki
---

A pipe, or a pipeline, consists in a chain of programms arranged so that
the output of each programm is the input of the next programm

A very basic sample

``` bash
ps aux | grep -e "bash"
```

What this sample does. *ps* reports the current running processes.
Instead of printing to the monitor, *grep* takes the input and print the
lines matching a pattern ( in this case "bash" ).
