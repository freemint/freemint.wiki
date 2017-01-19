---
title: Debugging through Falcon's serial port
permalink: wiki/Debugging_through_Falcon's_serial_port/
layout: wiki
---

1.  The first thing you need is a debug kernel which has all the debug
    info included in the binary. By default the debug kernel built is
    only valid for 040 and 060 CPUs, so if you don't have an accelerator
    with one of those CPUs you will need to edit the file [markup
    KERNELDEFS](http://sparemint.org/cgi-bin/cvsweb/freemint/sys/KERNELDEFS?rev=1.47&content-type=text/x-cvsweb)
    to get the right kernel for you.
2.  Deactivate the module scc.xdd from your system directory. SCC is the
    chip responsible for serial communication in the Falcon. Computers
    with an MFP chip can use direct MFP debug output. See the [New debug
    facilities](/wiki/FreeMiNT_1.16.0_readme#New_debug_facilities "wikilink")
    for more informations about it.
3.  Install [HSMODEM](http://www.flinny.demon.co.uk/download.html).
    Falcon BIOS ROM serial functions are very buggy, if you use these
    functions your system will crash sooner or later after some debug
    messages are sent to the serial port.
    [HSMODEM](http://www.flinny.demon.co.uk/download.html) replaces
    those buggy functions by more reliable ones.
4.  Default settings are 19200 and 8N1, those have to be configured in
    the terminal program in the computer that is attached to your
    Falcon. You can increase speed later from HSMODEM control panel
    (CPX) and readjust it in the terminal program.

When booting the kernel will show version and identification, then you
can press shift key to access the boot built-in menu. There you can
select the debug output device (key 8), choose "AUX:, modem" for Falcon
serial port. Also the debug level can be chosen from here (key 7). Debug
level can be changed also during runtime from the terminal program
pressing key 2 to increase it and key 1 to decrease it. For more
information about how to control debug from your terminal or console see
the file
[/sys/debug.c](http://sparemint.org/cgi-bin/cvsweb/freemint/sys/debug.c?rev=1.32&content-type=text/x-cvsweb-markup)
in kernel sources.
