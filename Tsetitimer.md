---
title: Tsetitimer
permalink: wiki/Tsetitimer/
layout: wiki
tags:
 - Coding
 - New MiNT system calls
---

### Tsetitimer()

**LONG Tsetitimer(*which, interval, value, ointerval, ovalue*)**

**WORD *which*;**  
**LONG *\*interval*;**  
**LONG *\*value*;**  
**LONG *\*ointerval*;**  
**LONG *\*ovalue*;**

<table>
<thead>
<tr class="header">
<th></th>
<th><p><strong>Tsetitimer()</strong> schedule an interval timer.</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p><strong>Opcode</strong></p></td>
<td><p>329 (0x0149)</p></td>
</tr>
<tr class="odd">
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p><strong>Availability</strong></p></td>
<td><p>Available when a <strong>'MiNT</strong>' cookie with a version of at least 1.11 exists.</p></td>
</tr>
<tr class="odd">
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p><strong>Parameters</strong></p></td>
<td><p><em><strong>which</strong></em> specifies the type of timer to use:<br />
<strong>ITIMER_REAL</strong> (0). The timer decrements in real time. A <em>'SIGALRM <strong>signal is delivered when the timer expires.<br />
</strong>ITIMER_VIRTUAL</em>' (1). The timer decrements in process virtual time. It runs only when the process is executing. A <strong>SIGVTALRM</strong> signal is delivered when it expires. <br />
<strong>ITIMER_PROF</strong> (2). The timer decrements both in process virtual time and when the system is running on behalf of the process. It is designed to be used by interpreters in statistically profiling the execution of interpreted programs. Each time the <strong>ITIMER_PROF</strong> timer expires, the '''SIGPROF '''signal is delivered.</p>
<p>The rest of the parameters are pointers to millisecond values.</p>
<p><strong><em>interval</em></strong> is the value to which the timer will be reset when it expires. It is useful to program a timer that sends signals at regular time intervals.</p>
<p><strong><em>value</em></strong> is the current timer value. You must initialize it to a non-zero value for the timer to be launched (give it the value of <strong><em>interval</em></strong> if you want regular signals).  When you want to stop it, call the function again with the '''LONG <strong>pointed to by</strong> ''value <em>'</em>set to 0. The <strong>LONG</strong> pointed to by <em>'</em>value <em>'</em>is not decreased as time passes.</p>
<p><strong><em>ointerval</em></strong> and <strong><em>ovalue</em></strong> are the values used for the last call of the function.</p></td>
</tr>
<tr class="odd">
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p><strong>Binding</strong></p></td>
<td><pre class="asm"><code>pea     ovalue
pea     ointerval
pea     value
pea     inteval
move.w  which,-(sp)
move.w  #$0149,-(sp)
trap    #1
lea     $12(sp),sp</code></pre></td>
</tr>
<tr class="odd">
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p><strong>Return Value</strong></p></td>
<td><p><strong>Tsetitimer()</strong> returns <strong>E_OK</strong> or a negative GEMDOS error code otherwise.</p></td>
</tr>
<tr class="odd">
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p><strong>Comments</strong></p></td>
<td><p>If you just want to run the timer once, maybe you can use <strong>Talarm()</strong> or <strong>Tmalarm()</strong>.</p></td>
</tr>
</tbody>
</table>


