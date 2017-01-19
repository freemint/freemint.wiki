---
title: Debug logging
permalink: wiki/Debug_logging/
layout: wiki
---

There are several ways for printing debug messages. Logging depends on
kernel debug level, compile time switches and the kind of kernel module
which you are developing.

Build in Kernel Debug Macros:
-----------------------------

These 3 debug macros should be available when the kernel is compiled
with -DDEBUG\_INFO (Please validate and correct this sentence...-
thanks.):

`KERN_ALERT x  - Outputs a String to /dev/alert, results in a message box pop up, only available after /dev/alert is loaded (usually when XAAES is loaded).     `  
`KERN_DEBUG x  - Outputs a String to the debug device (when kernel debug level >= DEBUG). `  
`KERN_TRACE x  - Outputs a String to the debug device (when kernel debug level >= TRACE). `

Where x is an string.

You can define macros to use them more convenient:

`#define MY_DEV_DBG(x) KERN_DEBUG(x)`

and then use the Macro like this:

`MY_DEV_DEBUG(("mydebug info"));`

kerinfo Debug Functions:
------------------------
