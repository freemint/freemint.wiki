---
title: Allocate Disk Space
permalink: wiki/Allocate_Disk_Space/
layout: wiki
---

Keeping Boot Partition
----------------------

-   Warn users that their existing BGM partition, where FreeMiNT kernel
    is previously installed, should be left intact. Provide screenshots
    how that's ensured in their tool

Creating New ext2 Partition
---------------------------

-   Explain the purpose of ext2 partition and recommend space to
    allocate. Specify FreeMiNT requirements (driver etc) for this
    partition to be accessible.
-   Show steps with screenshots how this is most comonly done on Atari
    platforms. Again warn users that caution should be applied not to
    enable any settings which would format the existing boot partition.
-   Inform users to remember the new parition’s drive letter so that
    they are able to navigate to it in the shell.

For Aranym and Emulator Users
-----------------------------

-   Include any special steps user must take or issues to be aware of
    when allocating disk space in thi sitation (e.g. limitation in
    aranym regarding HostFS driver in regards to ext2 type)
-   Include link to part of Aranym’s documentation on how to create ext2
    partition.

