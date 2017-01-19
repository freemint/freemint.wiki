---
title: Minix.xfs
permalink: wiki/Minix.xfs/
layout: wiki
tags:
 - Filesystem
---

This is a full working *minix* filesystem driver for FreeMiNT. The
complete project is copyrighted by the GNU Public License. It can read
and write the actual *minix* version as implemented in Minix for
example. You can initialize the partition with
[minit](minit "wikilink"). Even thought *minixfs* was superceeded by
*ext2fs*, one good thing is that it's allows some older TOS software to
use long file names under MiNT, software that also requires case
sensitive and 8.3 filenames (eg. Devpac 2).

Requirements
============

*minix.xfs* requires a XHDI compatible harddisk driver. It also requires
a recent FreeMiNT version (at least 1.15.1 beta 0.6). The right version
is checked on startup.

Tips & Tricks
=============

Make sure that your minix partition is recognised by the hard disk
driver. You can achieve this by setting its partition ID to **MIX**.

Installation
============

*minix.xfs* should be placed in the same folder as *mint.cnf*. Do not
mix and match binaries from different kernel versions. Use the version
found in the **XFS** folder in your FreeMiNT distribution (including
daily builds). Use [minit](minit "wikilink") to initialize the
partition.

WARNING
=======

BE CAREFUL WHEN USING *MINIT*. MAKE SURE YOU SPECIFY THE CORRECT DRIVE
WHEN USING THIS PROGRAM, AS ANY DATA ON THAT DRIVE WILL BE LOST.

History
=======

See in ChangeLog for more details
