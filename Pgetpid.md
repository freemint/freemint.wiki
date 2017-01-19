---
title: Pgetpid
permalink: wiki/Pgetpid/
layout: wiki
tags:
 - Coding
 - New MiNT system calls
---

### getpid()

*' WORD Pgetpid( VOID )*'

<table>
<tbody>
<tr class="odd">
<td></td>
<td><p><strong>Pgetpid()</strong> returns the PID of the calling process.</p></td>
</tr>
<tr class="even">
<td><p><strong>Opcode</strong></p></td>
<td><p>267 (0x010b)</p></td>
</tr>
<tr class="odd">
<td><p><strong>Availability</strong></p></td>
<td><p>If the MiNT cookie is present.</p></td>
</tr>
<tr class="even">
<td><p><strong>Parameters</strong></p></td>
<td><p>none.</p></td>
</tr>
<tr class="odd">
<td><p><strong>Binding</strong></p></td>
<td><pre class="asm"><code>move.w #$010b,-(sp)
trap #1
addq.l #6,sp</code></pre></td>
</tr>
<tr class="even">
<td><p><strong>Return Value</strong></p></td>
<td><p>The <strong>WORD</strong> returned contains the Process IDentifier (pid) of the calling process. This PID is unique and uniquely identifies the process among other processes within the system.</p></td>
</tr>
<tr class="odd">
<td><p><strong>Comments</strong></p></td>
<td><p><br />
A PID is dynamically assigned to a process when it is created. You should make no assumption on the PID a process may have. For the kernel, the PID is a <strong>WORD</strong> but when you program in C, you should use the <strong>pid_t</strong> type, which complies with the POSIX standard. The FreeMiNT kernel's PID is always 0.<br />
<br />
<br />
The PID is useful when it is important to identify a process among others in the system. Knowing the PID of a program, it is possible to do a lot of things: send it a signal with [Psignal.html Psignal()], look for its name in /proc by searching with a &quot;*.xxx&quot; mask (xxx is the PID of the program which name we wanna know), etc.<br />
</p></td>
</tr>
<tr class="even">
<td><p><strong>See Also</strong></p></td>
<td><p><strong><a href="Pgetppid" class="uri" title="wikilink">Pgetppid</a>()</strong></p></td>
</tr>
</tbody>
</table>


