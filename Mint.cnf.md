---
title: Mint.cnf
permalink: wiki/Mint.cnf/
layout: wiki
---

This file contains a set of commands and variables that determines how
FreeMiNT will behave when started. The file can be edited with a text
editor. Have a look at the [mint.cnf example
file.](mint.cnf_example_file. "wikilink") how it should look like.

### Commands

\#  
This indicates a comment. Everything after a \# on a line is considered
a comment and is ignored.

<!-- -->

alias  
This command creates a "fake" drive, which in reality are folders on
real drives. Example:

``` bash
alias k: u:\c\mint
```

This will create a drive K: which actually points to u:\\c\\mint

cd  
Change the current working directory. Example:

``` bash
cd u:\
```

echo  
Print a string to the console. Example:

``` bash
echo Starting system...
```

exec  
This command can execute programs while interpreting **mint.cnf**. All
filesystem drivers are loaded at this point, so the progam to be
executed can be located on any valid filesystem. However, GEM is not
initialized at this point so only TOS programs can be executed. This
command is normally used to run programs or scripts to initialize e.g.
[MiNTnet](/wiki/MiNTnet "wikilink") or other system services. Example:

``` bash
exec c:\mint\bin\sh.ttp c:/mint/bin/fscheck.sh
```

This command will run the \[\[shell\] sh.ttp which will execute the
[shell-script](shell-script "wikilink") fscheck.sh.

include  
Include another text file as a part of the **mint.cnf** file.

``` bash
include u:\c\mint\config.cnf
```

ren  
This command is used to rename devices during boot. Example:

``` bash
ren u:\dev\modem2 u:\dev\ttyS1
```

Be careful when doing this. Some programs might expect the devices to
have their default names, and will not find the device if it has been
renamed. It might be better to create a [symbolic
link](symbolic_link "wikilink") to the device instead.

sln  
Create a symbolic link ([symlink](symlink "wikilink")) on the unified
filesystem (**u:\\**) and the device filesystem (**u:\\dev**).

``` bash
sln u:\path\filename u:\path\linkname
```

This will create a file **linkname** which actually points to the file
**filename**.

It's possible to create symbolic links on all filesystems that supports
it. However, it is not recommended to create symlinks on regular
partitions with this command, as it will be done on each startup. Use
the desktop or the [ln](ln "wikilink") shell command to create permanent
symlinks on ordinary partitions.

setenv  
Define an [environment variable](environment_variable "wikilink").
Syntax:

``` bash
setenv VARIABLENAME variable contents
```

### Configuration variables

FDC\_HIDE\_B  
Tells the MiNT to remove floppy drive B: from the system. It is useful
on single floppy systems to get rid of "Insert disk B: into drive A:"
messages from the AES. Default is NO.

`FDC_HIDE_B=YES`

FS\_CACHE\_SIZE  
Specifies the size of [disk cache](disk_cache "wikilink") in kilobytes
for the internal caching module. Default is 128.

`FS_CACHE_SIZE=512`

FS\_CACHE\_PERCENTAGE  
Specifies the size of the disk cache (in percents) to be filled with
linear reads. The default is 5.

`FS_CACHE_PERCENTAGE=10`

FS\_NEWFATFS  
Enables the new FAT filesystem driver for selected FAT filesystems. The
old TOS FS will be used otherwise. The default depends on whether the
TOSFS driver is compiled into the kernel or not. If it is, all drives
are TOSFS by default. If not,all drives are NEWFATFS by default and this
keyword has no effect. TOSFS is by default not compiled into the kernel.

`FS_NEWFATFS=A,B,C,D,E,F,G,H,I,J,K,L,M,N,O,P,Q,R,S,T,V,W,X,Y,Z`

FS\_UPDATE  
Set update time for system update daemon in seconds default is 5, it
isn't recommended to use a value less than 4.

`FS_UPDATE=10`

FS\_VFAT  
enables VFAT extension for selected drives. The VFAT extension is
disabled by default. If you use both TOS and MiNT, better don't enable
VFAT extension on your boot drive.

`FS_VFAT=D,E,F,G`

FS\_VFAT\_LCASE  
YES tells the kernel to return lowercase filenames from VFAT directory
searches. The default is NO.

`FS_VFAT_LCASE=YES`

FS\_WB\_ENABLE  
Enables writeback cache for selected drives. The writeback cache is
disabled by default. Also, it does not have any effect for TOSFS drives.
Enabling the writeback cache will greatly increase disk performance.
When it's used, you can minimize or disable any caches in your harddisk
driver.

`FS_WB_ENABLE=C,D,E,F`

FS\_WRITE\_PROTECT  
Software write protection on filesystem level.

`FS_WRITE_PROTECT=R,S`

GEM  
If the MiNT is supposed to execute GEM, you should specify the full path
and filename. You can also request MiNT to execute the TOS AES residing
in ROM. **WARNING**: this is not recommended, you should use a GEM
version instead, that is multitasking friendly. If your init program is
not GEM, you should use INIT

`GEM=u:/c/mint/xaaes/xaloader.prg`  
`GEM=ROM`

GEMDOS\_AUX  
Define output file for RS-232 devices. The argument must be a pathname.
For best results, the convention u:/drive/pathname should be used for
all specified pathname from now on.

`GEMDOS_AUX=u:/c/mint/aux.out`

GEMDOS\_CON  
Define output file for console devices. The argument must be a pathname.
For best results, the convention u:/drive/pathname should be used for
all specified pathname from now on.

`GEMDOS_CON=u:/c/mint/con.out`

GEMDOS\_PRN  
Define output file for printer devices. The argument must be a pathname.
For best results, the convention u:/drive/pathname should be used for
all specified pathname from now on.

`GEMDOS_PRN=u:/c/mint/prn.out`

INIT  
If your init program is not GEM, you should use INIT. If you leave both
commands commented out, the MiNT will attempt to execute a file called
\`sh.tos' found in the system directory (the same where the mint.cnf
resides), and if this fails, the internal minimum shell will be
executed. Before the MiNT executes the rest of the operating system, it
is usually the best to change the current directory to the top directory
of all filesystems. *FreeMiNT 1.16.0 does this automatically.*

`INIT=u:/c/mint/init.prg`

KBD\_AT\_CAPS  

<!-- -->

KERN\_BIOSBUF  
Controls how BIOS I/O is performed. Normally, MiNT tries to buffer this
to provide a (considerable) improvement in speed. However, some
applications may get upset by this. KERN\_BIOSBUF=NO turns off all
buffering for maximum compatibility. The default is YES.

`KERN_BIOSBUF=YES`

KERN\_DEBUG\_DEVNO  
Defines the BIOS device number to which the info should be sent. Devno
can be:

-   0=printer
-   1=aux/modem
-   2=screen (console)
-   3=midi
-   4=keybrd
-   5=raw.
-   6=modem1 ( Mega STe and TT only )
-   7=modem2 ( Mega STe and TT only )
-   8=serial1 ( on TT and serial2 on Mega STe
-   9=serial2 ( TT only )

The default is the console.

`KERN_DEBUG_DEVNO=2`

KERN\_DEBUG\_LEVEL  
Controls output of global debugging information. The higher the level,
the more stuff MiNT will spew about about what it's doing. The average
user doesn't want to hear about this stuff, so the default is 1, i.e.
display ALERT messages only. Note that you need a debug kernel to get
more: normal kernels do not contain so much debug information.

`KERN_DEBUG_LEVEL=1`

KERN\_MPFLAGS  
Controls the memory protection behaviour. Its argument is a bitfield.
Only the bit 0 is defined: 1 means, that more strict model of the
protection should be enabled. Some programs may refuse to run, so the
default is 0.

`KERN_MPFLAGS=1`

KERN\_SECURITY\_LEVEL  
Enables the appropriate security level:

-   0 - recommended for single user setups, like MultiTOS (default).
-   1 - recommended for multiuser setups, like KGMD.
-   2 - full protection, unsupported by software, thus discouraged.

KERN\_SLICES  
Controls how long a process may run before being interrupted. The number
means an amount of 20 ms time intervals. The default value (2) is
usually best, but if you tend to run very processor intensive
applications in the foreground, you might want to put KERN\_SLICES=3
(this makes CPU hogs get more time than they otherwise would). The
smaller the KERN\_SLICES value, your processes have faster response time
but the general performance is worse. Very fast machines however, may
benefit from setting 1 here.

`KERN_SLICES=2`

PROC\_MAXMEM  
Gives the maximum amount of memory that any process may use (in
kilobytes). The default is to make this unlimited, but if you have a lot
of memory and/or programs that grab more memory than they should, try
setting this. E.g. to limit processes to 4096K of memory, remove the
'\#' at the beginning of the next line. **WARNING: the process will not
be allowed to allocate memory beyond the limit, and it won't "see" more
memory as available from the system. Please understand that programs
like "free" (or any other that interrogates the system how much memory
is available) is a process as well, thus it will undergo this limit
too!** Decent shells (desktops) allow you to limit the maximum amount of
memory independently for each program.

`PROC_MAXMEM=4096`

TPA\_FASTLOAD  
Forces fast loading (without zeroing all the memory) for all programs.
This defines a default state, that can be modified later via appropriate
kernel calls (use MiNT Setter utility to toggle it later when neessary,
without reboots). TPA\_FASTLOAD=NO (default) means that the information
from the program header will be used to decide (this is like TOS does).

`TPA_FASTLOAD=YES`

TPA\_INITIALMEM  
Set maximum additional TPA size for new processes (in kilobytes). The
default is 1024. Better keep it low (1024 is what we call low) if your
machine has 4 MB RAM or less.

`TPA_INITIALMEM=4096`
