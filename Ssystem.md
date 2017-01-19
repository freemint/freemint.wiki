---
title: Ssystem
permalink: wiki/Ssystem/
layout: wiki
tags:
 - Coding
 - New MiNT system calls
---

### Ssystem()

**LONG Ssystem( *mode*, *arg1*, *arg2*)**

''' WORD *mode*;  
LONG *arg1*;  
LONG *arg2*;  
'''

<table>
<thead>
<tr class="header">
<th></th>
<th><p><strong>Ssystem()</strong> is a multipurpose call controlling Cookie Jar, memory access and various system settings.</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p><strong>Opcode</strong></p></td>
<td><p>340 (0x0154)</p></td>
</tr>
<tr class="odd">
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p><strong>Availability</strong></p></td>
<td><p>Available when a <strong>'MiNT</strong>' cookie with a version of at least 1.15 exists.</p></td>
</tr>
<tr class="odd">
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p><strong>Parameters</strong></p></td>
<td><p><em>arg1</em> and <em>arg2</em> are long parameters specific for a particular <em>mode</em>. If a <em>mode</em> doesn't use a parameter, it is usually ignored, but should be set to a zero for future compatibility. <em>mode</em> specifies a particular action as follows:</p></td>
</tr>
<tr class="odd">
<td></td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><center>
<p><strong><em><font size="2">mode</font></em></strong></p>
</center></td>
</tr>
<tr class="odd">
<td></td>
<td><center>
<p><strong>S_OSNAME</strong><br />
(0x0000)</p>
</center></td>
</tr>
<tr class="even">
<td></td>
<td><center>
<p><strong>S_OSXNAME</strong><br />
(0x0001)</p>
</center></td>
</tr>
<tr class="odd">
<td></td>
<td><center>
<p><strong>S_OSVERSION</strong><br />
(0x0002)</p>
</center></td>
</tr>
<tr class="even">
<td></td>
<td><center>
<p><strong>S_OSHEADER</strong><br />
(0x0003)</p>
</center></td>
</tr>
<tr class="odd">
<td></td>
<td><center>
<p><strong>S_OSBUILDDATE</strong><br />
(0x0004)</p>
</center></td>
</tr>
<tr class="even">
<td></td>
<td><center>
<p><strong>S_OSBUILDTIME</strong><br />
(0x0005)</p>
</center></td>
</tr>
<tr class="odd">
<td></td>
<td><center>
<p><strong>S_OSCOMPILE</strong><br />
(0x0006)</p>
</center></td>
</tr>
<tr class="even">
<td></td>
<td><center>
<p><strong>S_OSFEATURES</strong><br />
(0x0007)</p>
</center></td>
</tr>
<tr class="odd">
<td></td>
<td><center>
<p><strong>S_GETCOOKIE</strong><br />
(0x0008)</p>
</center></td>
</tr>
<tr class="even">
<td></td>
<td><center>
<p><strong>S_SETCOOKIE</strong><br />
(0x0009)</p>
</center></td>
</tr>
<tr class="odd">
<td></td>
<td><center>
<p><strong>S_GETLVAL</strong><br />
(0x000a)</p>
</center></td>
</tr>
<tr class="even">
<td></td>
<td><center>
<p><strong>S_GETWVAL</strong><br />
(0x000b)</p>
</center></td>
</tr>
<tr class="odd">
<td></td>
<td><center>
<p><strong>S_GETBVAL</strong><br />
(0x000c)</p>
</center></td>
</tr>
<tr class="even">
<td></td>
<td><center>
<p><strong>S_SETLVAL</strong><br />
(0x000d)</p>
</center></td>
</tr>
<tr class="odd">
<td></td>
<td><center>
<p><strong>S_SETWVAL</strong><br />
(0x000e)</p>
</center></td>
</tr>
<tr class="even">
<td></td>
<td><center>
<p><strong>S_SETBVAL</strong><br />
(0x000f)</p>
</center></td>
</tr>
<tr class="odd">
<td></td>
<td><center>
<p><strong>S_SECLEVEL</strong><br />
(0x0010)</p>
</center></td>
</tr>
<tr class="even">
<td></td>
<td><center>
<p><strong>S_RUNLEVEL</strong><br />
(0x0011)</p>
</center></td>
</tr>
<tr class="odd">
<td></td>
<td><center>
<p><strong>S_TSLICE</strong><br />
(0x0012)</p>
</center></td>
</tr>
<tr class="even">
<td></td>
<td><center>
<p><strong>S_FASTLOAD</strong><br />
(0x0013)</p>
</center></td>
</tr>
<tr class="odd">
<td></td>
<td><center>
<p><strong>S_SYNCTIME</strong><br />
(0x0014)</p>
</center></td>
</tr>
<tr class="even">
<td></td>
<td><center>
<p><strong>S_BLOCKCACHE</strong><br />
(0x0015)</p>
</center></td>
</tr>
<tr class="odd">
<td></td>
<td><center>
<p><strong>S_FLUSHCACHE</strong><br />
(0x0016)</p>
</center></td>
</tr>
<tr class="even">
<td></td>
<td><center>
<p><strong>S_CTRLCACHE</strong><br />
(0x0017)</p>
</center></td>
</tr>
<tr class="odd">
<td></td>
<td><center>
<p><strong>S_INITIALTPA</strong><br />
(0x0018)</p>
</center></td>
</tr>
<tr class="even">
<td></td>
<td><center>
<p><strong>S_CTRLALTDEL</strong><br />
(0x0019)</p>
</center></td>
</tr>
<tr class="odd">
<td></td>
<td><center>
<p><strong>S_DELCOOKIE</strong><br />
(0x001a)</p>
</center></td>
</tr>
<tr class="even">
<td></td>
<td><center>
<p><strong>S_LOADKBD</strong><br />
(0x001b)</p>
</center></td>
</tr>
<tr class="odd">
<td></td>
<td><center>
<p><strong>S_CLOCKMODE</strong><br />
(0x0064)</p>
</center></td>
</tr>
<tr class="even">
<td></td>
<td><center>
<p><strong>S_KNAME</strong><br />
(0x0384)</p>
</center></td>
</tr>
<tr class="odd">
<td></td>
<td><center>
<p><strong>S_CNAME</strong><br />
(0x038e)</p>
</center></td>
</tr>
<tr class="even">
<td></td>
<td><center>
<p><strong>S_CVERSION</strong><br />
(0x038f)</p>
</center></td>
</tr>
<tr class="odd">
<td></td>
<td><center>
<p><strong>S_CDEFINES</strong><br />
(0x0390)</p>
</center></td>
</tr>
<tr class="even">
<td></td>
<td><center>
<p><strong>S_COPTIM</strong><br />
(0x0391)</p>
</center></td>
</tr>
<tr class="odd">
<td></td>
<td><center>
<p><strong>S_DEBUGLEVEL</strong><br />
(0x03e8)</p>
</center></td>
</tr>
<tr class="even">
<td></td>
<td><center>
<p><strong>S_DEBUGDEV</strong><br />
(0x03e9)</p>
</center></td>
</tr>
<tr class="odd">
<td></td>
<td><center>
<p><strong>S_TIOCMGET</strong><br />
(0x54f8)</p>
</center></td>
</tr>
<tr class="even">
<td><p><strong>Binding</strong></p></td>
<td><pre class="asm"><code> move.l  arg2,-(sp)
 move.l  arg1,-(sp)
 move.w opcode,-(sp)
 move.w  #$0154,-(sp)
 trap    #1
 lea     $0c(sp),sp</code></pre></td>
</tr>
<tr class="odd">
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p><strong>Caveats</strong></p></td>
<td><p><strong>Ssystem()</strong> was first introduced as of MiNT version 1.14.6, but it is considered fully functional as of MiNT version 1.15.0 <strong>release</strong>.</p>
<p>The <strong>S_OSHEADER</strong> opcode should be only used for fetching the TOS version number when running MiNT versions below 1.15.0 release.</p>
<p>The <strong>S_FLUSHCACHE</strong>, <strong>S_CTRLCACHE</strong>, <strong>S_DEBUGLEVEL</strong> and <strong>S_DEBUGDEV</strong> are supported as of MiNT version 1.15.1 release.</p>
<p>You should <strong>never</strong> use <strong>Ssystem(S_TIOCMGET, ...);</strong> in own programs.</p>
<p>The <strong>Ssystem()</strong> behaviour does <em>not</em> depend on the <strong>S_SECLEVEL</strong> settings.</p>
<p>Any values returned by the kernel on <em>reserved</em> fields should be considered undocumented and no software should rely on them.</p></td>
</tr>
<tr class="odd">
<td><p><strong>Comments</strong></p></td>
<td><p>Its strictly encouraged to access GEMDOS variables and system vectors via the <strong>Ssystem()</strong>, because this way is considered safe for multiuser setups. For example, you can access the cookie jar pointer using <strong>Ssystem(S_GETLVAL, 0x05a0, NULL)</strong>, though if TOS compatibility is the issue, you should rather use <strong>Setexc(0x05a0&gt;&gt;2, -1)</strong>.</p>
<p>Prior to any further <strong>Ssystem()</strong> usage, your application should first check if the kernel supports this call. If it does, the <strong>Ssystem(-1, 0L, 0L);</strong> should return a zero.</p>
<p><strong>Ssystem()</strong> is used and supported by the MiNT Library as of patchlevel 48.</p></td>
</tr>
<tr class="even">
<td><p><strong>See also</strong></p></td>
<td><p>[tgettimeofday.html <strong>Tgettimeofday()</strong>], [tsettimeofday.html <strong>Tsettimeofday()</strong>]</p></td>
</tr>
</tbody>
</table>


