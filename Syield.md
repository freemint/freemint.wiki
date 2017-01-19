---
title: Syield
permalink: wiki/Syield/
layout: wiki
tags:
 - Coding
 - New MiNT system calls
---

### Syield()

**VOID Syield( VOID )**

<table>
<thead>
<tr class="header">
<th></th>
<th><p>'''Syield '''surrenders the remainder of the callers' current process timeslice.</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p><strong>Opcode</strong></p></td>
<td><p>255 (0x00ff)</p></td>
</tr>
<tr class="odd">
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p><strong>Availability</strong></p></td>
<td><p>If the MiNT cookie is present.</p></td>
</tr>
<tr class="odd">
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p><strong>Parameters</strong></p></td>
<td><p>none.</p></td>
</tr>
<tr class="odd">
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p><strong>Binding</strong></p></td>
<td><pre class="asm"><code>move.w  #$00ff,-(sp)
trap    #1
addq.l  #2,sp</code></pre></td>
</tr>
<tr class="odd">
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p><strong>Return Value</strong></p></td>
<td><p>none.</p></td>
</tr>
<tr class="odd">
<td><p><strong>Comments</strong></p></td>
<td><p>This functions is for gentle processes which don't want to hog the CPU. FreeMiNT give time slices to each running process (that's basics of preemptive multitasking). A process may not need all the CPU time it is allocated. For instance, imagine that a process is waiting for a condition to become true. To detect when the condition comes true, it keeps polling it (performing a test in a loop). But as a test doesn't take too much CPU time, there will be a lot of loops in a time slice. <br />
If the response time is not critical, the process may afford to do one test per time slice (a time slice is typically 10 or 20ms), and if the condition has still not changed, yield the rest of its time slice to other processes so that they can use it to do more useful things than polling a variable. It does that by calling <strong>Syield</strong>. <br />
A kind process that calls <strong>Syield</strong> is rewarded (it keeps the same priority for the next time slice) wheras a process polling like mad will be punished (lower priority) so it's worth being nice.<br />
</p></td>
</tr>
<tr class="even">
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p><strong>See Also</strong></p></td>
<td><p><strong><a href="Supexec" class="uri" title="wikilink">Supexec</a>()</strong></p></td>
</tr>
</tbody>
</table>


