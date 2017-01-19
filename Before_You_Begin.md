---
title: Before You Begin
permalink: wiki/Before_You_Begin/
layout: wiki
---

Install FreeMiNT
----------------

FreeMiNT is the operating system SpareMiNT is intended for. Both its
tools and the packages it manages, need FreeMiNT to work.

If your Atari is not running FreeMiNT yet, here are some useful pages
you'll want to visit first. They will help you learn more about it and
show you how to install it on your computer:

[FreeMiNT Section on this Site](/wiki/FreeMiNT "wikilink")  
There is an "about freemint" section on this this wiki covering various
FreeMiNT topics. Make sure you check it out first!

[Installing FreeMiNT by Hand](/wiki/Paul's_guide "wikilink")  
If you're about to install FreeMiNT, be sure to look at this page. It's
an excellent set of installation notes detailing everything from system
requirements to specific files and drivers to install.

[MiNT Installation Guide Intro](https://sites.google.com/site/probehouse/mint-os-for-atari)  
Even if a little outdated, Probe House Software's website has a great
section on installing FreeMiNT (freemint-1.16.1-beta).

[FreeMiNT Release Notes](http://sparemint.org/sparemint/mint/kernel/1.16.1/readme.txt)  
The official kernel release notes (v1.16.1) are a bit more technical
source of information. Be sure to check "Installation" section.

Understanding SpareMiNT
-----------------------

As you are aware by now, SpareMiNT can be thought of as a collection of
free software packages for FreeMiNT. The packages are maintained in a
central [repository](http://sparemint.org/sparemint/html/packages.html)
and can be installed on your computer by a special tool called RedHat
Package Manager or [RPM](http://rpm.org) for short.

Most of the software packages in the SpareMiNT archive, including the
RPM tool itself, originate in the GNU Open-source community. Thanks to
the Unix nature of FreeMiNT, it was possible to bring a lot of GNU
software source code over to Atari platform, compile it and distribute
it to FreeMiNT users as downloadable packages.

RPM is a tool that lets you manage SpareMiNT packages on your computer
in a controlled, scripted manner. You may be used to copying a directory
onto your C:\\ drive to install a program. Unix software is often
written to follow specific path and diretory naming convention and may
scatter its files into several such directoris. Since it is not just one
directory to copy and deal with, it is therefore trickier to correctly
install and uninstall everything manually.

To control this process, we have packages. Besides files to install,
packages also contain installation instructions. RPM uses these
instructions to know where to put all the files when installing and
consequently, where to remove them from when removing software. There
are also "dependencies" which tell RPM what software needs to exist
before something can be installed. Wit, you could install something,
only to find out later that it doesn't work for you because you are
missing some (one or more) other piece of software.

SpareMiNT Installation Overview
-------------------------------

SpareMiNT packages you'll install will add extra functionality to your
FreeMiNT, bringing it closer to a true Unix operating system. You may
however, already have some of these tools installed, either manually or
as part of some other FreeMiNT distribution such as KGMD, available in
the 90's.

In this guide we will assume that you are starting from scratch — a
FreeMiNT installation which had minimum of these Unix tools
pre-installed. And if your FreeMiNT setup is a little different, it
should not prevent you from starting with SpareMiNT — you'll just need
to adjust some of the steps for your situation.

To build your SpareMiNT distribution, you will:

1.  Make sure you have a Unix hard drive partition
2.  Copy the minimum set of files for the root file system
3.  Establish root (admin) user and a minimum set of user groups
4.  Have RPM update itself to the latest version, if it can
5.  Be ready to install other packages

After installing SprareMiNT and its central tool RPM, you will be able
to manage packages on your computer using a workflow like this:

1.  Search for a package on the repository and download it to your
    computer
2.  Install it using RPM to your *ext2* parition
    -   If the package has dependencies, download them as well and
        install them first
3.  Use the software, either as a shell command or by running it from
    your desktop, if it has a graphical UI
4.  Finally after some use, remove it if not needed aymore or update it
    to a more recent version, again with RPM

  

