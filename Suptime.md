---
title: Suptime
permalink: wiki/Suptime/
layout: wiki
tags:
 - Coding
 - New MiNT system calls
---

### Suptime()

**LONG Suptime( *uptime*, *loadaverage* )**

**LONG *\*uptime*;  
LONG *\*loadaverage*;**

<table>
<thead>
<tr class="header">
<th></th>
<th><p><strong>Suptime()</strong> returns the current uptime and load averages from the system.</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p><strong>Opcode</strong></p></td>
<td><p>319 (0x013f)</p></td>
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
<td><p><em>uptime</em> is a pointer to a <strong>LONG</strong> value that will be filled with the current amount of seconds elapsed since last reboot.</p>
<p><em>loadaverage</em> is a pointer to a three longword array, that will be filled with the current load averages (for last 1, 5 and 15 minutes).</p></td>
</tr>
<tr class="odd">
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p><strong>Binding</strong></p></td>
<td><pre class="asm"><code>pea loadaverage
pea uptime
move.w  #$013f,-(sp)
trap    #1
lea $0a(sp),sp</code></pre></td>
</tr>
<tr class="odd">
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p><strong>Return Value</strong></p></td>
<td><p><strong>Suptime()</strong> returns <strong>E_OK</strong> or a negative GEMDOS error code otherwise (actually it may be only <strong>ENOSYS</strong> if the call is not supported...).</p></td>
</tr>
<tr class="odd">
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p><strong>Comments</strong></p></td>
<td><p>The load average value is calculated using the following formula:</p>
<p><code>sum += (new_load - old_load) * LOAD_SCALE;</code><br />
<code>load_avg = sum / MAX_SIZE;</code></p>
<p><code>where </code><strong><code>LOAD_SCALE</code></strong><code> is 2048, </code><strong><code>MAX_SIZE</code></strong><code> is the number of 5 second periods in the specified amount of time (12 for 1 min., 60 for 5 min. and 180 for 15 min). </code><em><code>new_load</code></em><code> is the number of currently running processes, </code><em><code>old_load</code></em><code> is the number of processes running </code><em><code>previous</code><code> </code><code>time</code></em><code>. A 'running' process is considered the one which is put onto run or ready queue.</code></p></td>
</tr>
</tbody>
</table>


