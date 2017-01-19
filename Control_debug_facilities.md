---
title: Control debug facilities
permalink: wiki/Control_debug_facilities/
layout: wiki
---

From the ATARI you can control the debug output messages with the keys
combination **CONTROL+ALT+F?**:

**F1**: increase debugging level.

**F2**: reduce debugging level.

**F3**: cycle out\_device.

Cycle is CON -&gt; PRN -&gt; AUX -&gt; MIDI -&gt; 6 -&gt; 7 -&gt; 8
-&gt; 9 -&gt; CON

(Note: BIOS devices 6-8 exist on Mega STe and TT, 9 on TT.)

**F4**: set out\_device to console.

**shift+F4**: enable/disable very depth fatfs/bio debugging (placed in
/ram).

**F5**: dump memory.

**shift+F5**: dump kernel allocated memory (placed in /ram).

**F6**: dump processes.

When is not a debug kernel it prints MiNT basepage.

**F7**: toggle debug\_logging.

**F8**: dump log.

You can also control the ATARI through the terminal program. Pressing a
key will stop the machine AFTER the next debug message is printed.
Pressing a key again continues. If the machine is stopped you can press
key **1-9** to call the appropriate debug feature like it's done on the
original machine with **CONTROL+ALT+F?** key.
