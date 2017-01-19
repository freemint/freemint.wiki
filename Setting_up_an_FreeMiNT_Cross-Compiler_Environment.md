---
title: Setting up an FreeMiNT Cross-Compiler Environment
permalink: wiki/Setting_up_an_FreeMiNT_Cross-Compiler_Environment/
layout: wiki
---

Installing RPM Packages for the FreeMiNT Cross Compiler Environment
-------------------------------------------------------------------

This Article is about installing RPM packages for your m68k-mint cross
compiler environment. It is useful if you want to compile packages
(which depend on other libraries) with the cross-compiler. Surely you
could just place the .lib files into the cross-compiler lib directory,
but often a lib package contains several other files (
pkg-config/libtool files comes to mind... ), so it's a good idea to
install the whole package.

This was tested with Ubuntu 10.04

### Create Sparemint Root:

(needed when package installs files to other directories than /usr/, but
that case isn't supported with the following commands)

``` bash
sudo mkdir /opt/sparemint
cd /opt/sparemint
sudo ln -s /usr/m68k-atari-mint/ usr
```

### Initialize the RPM Database:

``` bash
sudo rpm --initdb --root /opt/sparemint
```

### Install package

This works as long as the package installs files only to the /usr
folder. If the package also installs to /etc or other folders, you
either have to add further relocations, or make use of the --root
argument. This example just shows the usage of --relocate. If your
system uses rpm as package management tool, you won't need the
--force-debian flag.

``` bash
sudo rpm --dbpath /opt/sparemint/rpm/ --relocate /usr=/opt/sparemint/usr --nodeps -ivh \
/tmp/libjpeg-devel-6b-4.m68kmint.rpm --force-debian --ignorearch --ignoreos
```

### Query if package installation was successfull:

``` bash
rpm -qa --dbpath /opt/sparemint/usr/lib/rpm/
```

Enable your systems pkg-config tool to be able to handle the libraries within your cross-compiler Environment
-------------------------------------------------------------------------------------------------------------

Makefiles often require the pkg-config tool to determine the
installation status of additional libraries, so if the package that you
want to cross-compile makes use of this tool (either for installation of
packages or to locate libraries and header files), you must tell
pkg-config to use the cross-compiler environment:

``` bash
mkdir /usr/m68k-atari-mint/lib/pkgconfig/
export PKG_CONFIG_PATH=/usr/m68k-atari-mint/lib/pkgconfig/
export PKG_CONFIG_LIBDIR=/usr/m68k-atari-mint/lib/pkgconfig/
```
