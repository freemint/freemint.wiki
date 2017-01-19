---
title: Mke2fs
permalink: wiki/Mke2fs/
layout: wiki
tags:
 - Tools
 - Filesystem
---

*mke2fs* is a filesystem creation tool. Main reason for this programm is
to build EXT2 partitions.

The use of latest *e2fsprogs* may cause problems on some systems (eg.
FireBee), in which case you can use the [older
package](http://sparemint.org/sparemint/mint/kernel/xfs/ext2fs/e2fsprogs-1.19-1.m68kmint.tar.gz)
(version 1.19 - 2000). This contains *mke2fs* version 1.25.

It requires a hard disk driver that support at least XHDI level 1.10, a
partition ID of **LNX** or **RAW**, and the
[ext2.xfs](ext2.xfs "wikilink") filesystem driver for MiNT.

If you start *mke2fs* without any parameter, you get the following
output:

``` bash
#./mke2fs
mke2fs 1.27 (8-Mar-2002)
Usage: ./mke2fs [-c|-t|-l filename] [-b block-size] [-f fragment-size]
        [-i bytes-per-inode] [-j] [-J journal-options] [-N number-of-inodes]
        [-m reserved-blocks-percentage] [-o creator-os] [-g blocks-per-group]
        [-L volume-label] [-M last-mounted-directory] [-O feature[,...]]
        [-r fs-revision] [-R raid_opts] [-qvSV] device [blocks-count]
```

Very simple example (creates an ext2 filesystem on driver letter D with
partiton label "Devel"):

``` bash
#./mke2fs -L "Devel" /d 
```
