---
title: Paul's guide
permalink: wiki/Paul's_guide/
layout: wiki
---

Welcome to the FreeMiNT installation guide. The files for specific
platforms are [listed here](#Specific_Installation_Files "wikilink") and
those looking to use alternate AES should [look
here](#Using_other_AES "wikilink"). For those of you wanting a change of
pace or for development and testing purposes, you can get the latest
[cvs kernel builds here](http://freemint.org/) (Note: if you are new to
MiNT, they are considered Development Only, and therefore may not be
stable).

System Requirements
-------------------

CPU : 68000, 68030, 68040 or 68060.  
RAM : 4Mb is minimum, atleast 14Mb is recommended.  
Disk space : 3Mb free on your boot partition. To install [SpareMiNT](/wiki/SpareMiNT "wikilink") or [EasyMiNT](http://atari.st-katharina-apotheke.de/) a free partition of atleast 244Mb is also required.  

### Emulators and Setups

-   For those of you without the appropriate hardware, the emulators
    [ARAnyM](http://aranym.org) and [Hatari](http://hatari.berlios.de/)
    maybe used on Windows, Mac OSX and Linux, as well as various other
    platforms (AmigaOS, Haiku, Darwin, etc).
    -   ARAnyM is better for everyday MiNT use as it supports TT-RAM,
        MMU + MiNT memory protection, accelerated VDI graphics, access
        to the host file system, more mature IDE emulation and
        networking.
    -   Hatari may help in debugging SW issues as Hatari has in general
        more accurate HW emulation and a full-featured debugger.
        Hatari's GEMDOS based host file system access cannot work with
        MiNT, so one needs to use disk images.
-   For a clean pre-built and simple starting point [ARAnyM
    AFROS](http://aranym.org/AFROS) can be used. Optionally you can
    upgrade the kernel and XaAES with more recent versions.
-   If you prefer a fully installed SpareMiNT distribution with
    graphical installer,
    [EasyMiNT](http://atari.st-katharina-apotheke.de/) is the place to
    start. EasyMiNT comes with a stable FreeMiNT version, but can be
    updated with more recent versions.

Installation Overview
---------------------

As of v1.16, the FreeMiNT kernel can be installed to a default current
folder, for example:

-   C:\\mint\\1-16-cur
-   C:\\mint\\1-17-cur

For immediate access to a working MiNT kernel, either a console or an
AES must be started from within the MiNT configuration. The process of
setting the configuration will depend on whether or not you are starting
from scratch, updating to a newer point release of the same version, or
upgrading from an older kernel version, and the type of installation you
are using, be it EasyMiNT or another SpareMiNT installation, or a
simpler AFROS style installation as used by ARAnyM.

-   Note: some systems should supply a VDI and driver, specifically with
    custom graphics hardware
      
    This can be fVDI or NVDI with a suitable screen driver for your
    hardware

For more detailed information on see the [FreeMiNT User
Manual](user_manual#Mint_Configuration "wikilink").

### Quick Start Guide

Except for the AFROS distribution, the following outlines the most
common files and folder setups required to correctly boot the FreeMiNT
kernel to the desktop using XaAES:

-   C:\\auto\\mint.prg - the chosen kernel placed last in your *auto*
    folder
-   C:\\mint\\1-17-cur - the default path of a 1.17 kernel distribution
-   C:\\mint\\1-17-cur\\mint.cnf - the FreeMiNT configuaration file
-   C:\\mint\\1-17-cur\\xaaes - the default path of XaAES in a 1.17
    kernel distribution
-   C:\\mint\\1-17-cur\\xaaes\\xaloader.prg - the XaAES loader set in
    *mint.cnf* or */etc/getty*
-   C:\\mint\\1-17-cur\\xaaes\\xaaes.km - the kernel module loaded by
    *xaloader.prg*
-   C:\\mint\\1-17-cur\\xaaes\\xaaes.cnf - the XaAES configuaration file
-   C:\\mint\\1-17-cur\\xaaes\\moose.adi - the XaAES mouse driver with
    wheel support

Scroll down to see a list of [Specific Installation
Files](#Specific_Installation_Files "wikilink") for your supported
platform.

Using other AES
---------------

The FreeMiNT kernel can be used with [other AES
replacements](other_AES_replacements "wikilink") apart from XaAES,
specifically the standard one contained in your platforms TOS ROM, but
also the older N.AES and the newer MyAES.

### Using TOS AES

Combined with changing the default *mint.cnf* setting
*init=u:/c/xaaes/xaloader.prg* to *gem=rom* the following are all that
is needed to get to the desktop.

-   C:\\auto\\mint.prg - the chosen kernel placed last in your *auto*
    folder
-   C:\\mint\\1-17-cur - the default path of a 1.17 kernel distribution
-   C:\\mint\\1-17-cur\\mint.cnf - the FreeMiNT configuaration file

Using INIT
----------

the command line tool *init*, usually found in *u:/bin/init* was
originally the only way to get to a usable front end for the MiNT
kernel, which was a console by default. Because of its history, *init*
can also used to *initialize* other parts of the system, with its final
task being to run either a console command line prompt, or one of the
previously mentioned AES replacments.

To use *init* to with the FreeMiNT kernel as the popular EasyMiNT
distribution does, the default *mint.cnf* setting
*init=u:/c/xaaes/xaloader.prg* needs to be changed to
*init=u:/bin/init*. The next task is to replace the correct setting in
the file *u:/etc/getty* and make sure the appropriate file system
structure us correctly in place as outlined above when using an AES
replacement, or that a suitable console program is available, like
*/bin/bash* in a SpareMiNT distribution.

Whatever choice you make here as to weather you want to start a console,
or a desktop, the correct path is needed to the chosen program on the
line found in */etc/getty* starting with:

-   tty0 =

The following settings are known to work correctly if the file
structures outlined above are present in there default installation
folders:

-   tty0 = /bin/sh
-   tty0 = /bin/bash
-   tty0 = /c/mint/1-17-cur/xaaes/xaloader.prg
-   tty0 = /c/gemsys/myaes/myaes.tos MYAES\_PATH=C:\\gemsys\\
-   tty0 = /c/n\_aes/naes.prg

For more detailed information on using *init* can be found
(???where???).

Naming Conventions
------------------

Because there are various platforms and CPU's on which the FreeMiNt
kernel and Kernel Modules can run, and the fact that each one requires
its own set of custom tweaks, most full FreeMiNT kernel packages or full
XaAES packages will contain multiple files with similar names. The
following outlines the naming conventions used when binaries are
supplied for multiple platforms and supported CPU's.

### mint.prg

The following describes the naming conventions used FreeMiNT kernel
binary and the CPU or platform they apply to. They do not have to be
renamed, just place one in the auto folder, or set *bootloader=* to the
correct path in the ARAnyM configuration file:

-   mintara.prg - an ARAnyM specific binary
-   mintdeb.prg - a Debian specific binary *(Isn't this a debug kernel??
    -Jo Even)*
-   mintmil.prg - a Milan specific binary
-   mintst.prg - a 68000 based Atar ST or STe binary
-   mint000.prg - a generic 68000 binary (including Debian 68k)
-   mint020.prg - a generic 68020 binary
-   mint030.prg - a generic 68030 binary
-   mint040.prg - a generic 68040 binary
-   mint060.prg - a generic 68060 binary

### xaaes.km

The following describes the naming conventions used for the XaAES kernel
modules and the CPU or platform they apply to. Which ever file is
chosen, it must be named *xaaes.km*, so some renaming of files may be
involved before you can successfully use your chosen kernel module:

-   xaaes.km - a generic 68030 binary (including Falcon and TT/030)
-   xaaesdeb.km - a Debian specific binary *(Debug version? -Jo Even)*
-   xaaesozk.km - a custom Milan binary as used by developer Odd Skancke
-   xaaesst.km - a 68000 based Atari ST or STe binary
-   xaaes000.km - a generic 68000 binary
-   xaaes040.km - a generic 68040 binary (including Milan and ARAnyM)
-   xaaes060.km - a generic 68060 binary

Driver Descriptions
-------------------

Below are listed the many available driver for filesystems, network
interfaces (cards), and other devices. If you are looking for drivers
specific to a platform, check the
[\#Specific\_Installation\_Files](#Specific_Installation_Files "wikilink")
listed further down this page.

### .XFS filesystem drivers

-   [aranym.xfs](aranym.xfs "wikilink") - the ARAnyM specific file
    system driver
-   [ext2.xfs](ext2.xfs "wikilink") - a Linux partition extension 2 file
    system driver
-   [hostfs.xfs](hostfs.xfs "wikilink") - the ARAnyM HostFS file system
    driver
-   [minix.xfs](minix.xfs "wikilink") - a Minix file system driver
-   [nfs.xfs](nfs.xfs "wikilink") - a network file system driver

### .XIF network interface drivers

-   [nfeth.xif](nfeth.xif "wikilink") - the Natural Features ethernet
    networking interface

### .XDD device drivers

-   [dsp56k.xdd](dsp56k.xdd "wikilink") - a generic 56k DSP sound driver
    (Falcon)
-   [flop\_raw.xdd](flop_raw.xdd "wikilink") - a generic floppy disk
    driver
-   [inet4.xdd](inet4.xdd "wikilink") - a generic IPv4 TCP/IP driver
-   [lp.xdd](lp.xdd "wikilink") - a generic local printer port driver
-   [nfstderr.xdd](nfstderr.xdd "wikilink") - the Natural Features
    Standard Error redirection driver
-   [xconout2.xdd](xconout2.xdd "wikilink") - extended console output
    driver

Specific Installation Files
---------------------------

The following are a list of specific files and their descriptions
considered the minimum installation for a fully working system on the
specified hardware or platform.

### Atari ST/STe

For a standard Atari ST/STe the following files should be used:

-   mint.prg - the kernel compiled for any base 68000 processor
-   xaaesst.km - the XaAES kernel module for any standard ST/e

### Atari Falcon and TT/030

For a standard Atari Falcon 030, Falcon fitted with
[CT2](/wiki/CT2 "wikilink") or [BlowUp FX](Falcon/FX "wikilink") and Atari
TT/030 the following files should be used:

-   mint030.prg - the kernel compiled for any 68030 processor
-   xaaes030.km - the XaAES kernel module for any 68030 processor

### Atari Falcon [CT60/CT63](/wiki/CT60/63 "wikilink")

For a Falcon fitted with a CT60 or CT63 the following files should be
used:

-   mint060.prg - the kernel compiled for any 68060 processor
-   xaaes060.km - the XaAES kernel module for any 68060 processor

### Atari Falcon with [Afterburner](/wiki/Afterburner "wikilink")

For a Falcon fitted with an [Afterburner](/wiki/Afterburner "wikilink") the
following files must be used:

-   mint040.prg - kernel compiled for any 68040 processor
-   xaaes040.km - the XaAES kernel module for any 68040 processor

### [Milan](/wiki/Milan "wikilink")

For a [Milan](/wiki/Milan "wikilink") - both Milan040 and Milan060 - the
following files should be used:

-   mintmil.prg - the kernel compiled for any Milan
-   xaaes040.km - the XaAES kernel module for any 68040 processor

### [Hades](/wiki/Hades "wikilink") 040

For a [Hades](/wiki/Hades "wikilink") fitted with a 68040 the following files
should be used:

-   mint040.prg - the kernel compiled for any 040 processor
-   xaaes040.km - the XaAES kernel module for any 68040 processor

### [Hades](/wiki/Hades "wikilink") 060

For a [Hades](/wiki/Hades "wikilink") fitted with a 68060 the following files
should be used:

-   mint060.prg - the kernel compiled for any 060 processor
-   xaaes060.km - the XaAES kernel module for any 68060 processor

### ARAnyM

For a ARAnyM which emulates a 68040 the following files should be used.

-   mintara.prg - the kernel compiled for ARAnyM
-   xaaes040.km - the XaAES kernel module for any 68040 processor
-   aranym.xfs - the ARAnyM specific file system driver
-   hostfs.xfs - the ARAnyM HostFS file system driver
-   nfeth.xif - the Natural Features ethernet networking interface
-   dsp56k.xdd - a generic 56k DSP sound driver *(What's the state of
    aranym's DSP emulation? -Jo Even)*
-   flop\_raw.xdd - a generic floppy disk driver
-   inet4.xdd - a generic IPv4 TCP/IP driver
-   lp.xdd - a generic local printer port driver
-   nfstderr.xdd - the Natural Features Standard Error redirection
    driver
-   xconout2.xdd - extended console output driver

