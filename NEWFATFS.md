---
title: NEWFATFS
permalink: wiki/NEWFATFS/
layout: wiki
---

FreeMiNT's real FAT XFS
-----------------------

FreeMiNT 1.15 and newer has it's own FAT filesystem driver. Previous
versions used TOS to access FAT drives. The new FAT filesystem driver is
integrated in the kernel.

NEWFATFS has many advantages:

-   Very fast.
-   Mostly configurable also on runtime.
-   Supports Microsofts VFAT extension.
-   Supports TOS and DOS partitions of any size.
-   Supports FAT32 partitions; partitions larger than 2 GB are no longer
    a problem.
-   Part of FreeMiNT, available in source for easy support.

To activate the new FAT filesystem (NEWFATFS), there is a new
configuration keyword to use in the configuration file (MiNT.CNF). With
a line like "NEWFATFS=A,D,E,F" the NEWFATFS will be active on A:, D:, E:
and F: (valid FAT partition only). **NB!** This keyword is redundant in
ordinary FreeMiNT kernels, as NEWFATFS is the default FAT filesystem
driver. The code for accessing FAT drives through TOS is normally left
out when compiling FreeMiNT.

VFAT can be configured at boot time in the configuration file with
"VFAT=<drives>" keyword (same syntax as NEWFATFS).

Write back cache can be activated at boottime with "WB\_ENABLE=<drives>"
keyword (same syntax as NEWFATFS).
