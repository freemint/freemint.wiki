---
title: Flop raw.xdd
permalink: wiki/Flop_raw.xdd/
layout: wiki
tags:
 - Hardware drivers
---

Basically, what this driver does is to install a character special
device called /dev/fd0 (the name is adjustable) which can be manipulated
almost like a normal file, but whose contents reflect the contents of
the floppy disk in drive A: (also adjustable).

There are a few things you can't do with /dev/ps0 that you can with a
real file:

-   delete it (well, you can, but then the device driver is lost and
    must be reloaded)
-   alter it's length (this is fixed at the length of the disk; attempts
    to seek further will silently fail)
-   stat it (again, you can, but you don't get anything useful out)

By default, it read double sided, 9 sector/track, 80 track disks in
drive A:, but you can alter all these things in the source and
recompile.

This is the modernized version of the floppy device driver. It lock now
the drive with [Dlock](http://toshyp.atari.org/en/00500f.html#Dlock).

The devices got fd0 (ex-ps0.. fd0 seems more logical to me), fh0 for HD
1.44meg and fx0, a fat HD format (1.6meg = 20 sectors/track). If you
wish to add others devices (other drive, different density..), you just
have to put their description in the array "drivers", and recompile!
Then you got a ready-to-work nice XDD driver!

``` c
static RAWDEV drivers [] =
{
        
        { "device_name", drive, tracks/sides, sides, sectors/track, bytes/sector }
};
```

<table>
<tbody>
<tr class="odd">
<td><p>device_name</p></td>
<td><center>
<dl>

<dd></center>
</dd>
</dl></td>
<td><p>ex: &quot;fd0&quot;, &quot;fh0&quot;, &quot;ps0&quot;... Note that all the devices will be in /dev</p></td>
</tr>
<tr class="even">
<td><p>drive</p></td>
<td><center>
<dl>

<dd></center>
</dd>
</dl></td>
<td><p>0 for drive A:<br />
1 for drive B:<br />
(no harddisk!)</p></td>
</tr>
<tr class="odd">
<td><p>tracks/side</p></td>
<td><center>
<dl>

<dd></center>
</dd>
</dl></td>
<td><p>80 is the standard</p></td>
</tr>
<tr class="even">
<td><p>sides</p></td>
<td><center>
<dl>

<dd></center>
</dd>
</dl></td>
<td><p>1 (single-sided) or 2 (double-sided)</p></td>
</tr>
<tr class="odd">
<td><p>sectors/track</p></td>
<td><center>
<dl>

<dd></center>
</dd>
</dl></td>
<td><p>9 is for DD MS-DOS disks<br />
18 for HD MS-DOS disks<br />
36 for ED disks.<br />
Of course don't surestimate your drive... If you put a greater value than standard it might be unreliable and slower!</p></td>
</tr>
<tr class="even">
<td><p>bytes/sector</p></td>
<td><center>
<dl>

<dd></center>
</dd>
</dl></td>
<td><p>512 is the standard</p></td>
</tr>
<tr class="odd">
<td><p>adviced values for sectors/track (values between braces are standard values)</p></td>
</tr>
<tr class="even">
<td><p>DD 3'5</p></td>
<td><center>
<dl>

<dd></center>
</dd>
</dl></td>
<td><p>[9] 10 11</p></td>
</tr>
<tr class="odd">
<td><p>HD 5'25</p></td>
<td><center>
<dl>

<dd></center>
</dd>
</dl></td>
<td><p>[15] 16 17</p></td>
</tr>
<tr class="even">
<td><p>HD 3'25</p></td>
<td><center>
<dl>

<dd></center>
</dd>
</dl></td>
<td><p>[18] 19 20 21 22</p></td>
</tr>
<tr class="odd">
<td><p>ED</p></td>
<td><center>
<dl>

<dd></center>
</dd>
</dl></td>
<td><p>[36] 37 38 39 40</p></td>
</tr>
<tr class="even">
<td><p>beware of higher values!</p></td>
</tr>
</tbody>
</table>


