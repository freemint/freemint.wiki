---
title: Other projects
permalink: wiki/Other_projects/
layout: wiki
---

fVDI CVS
========

[fVDI](http://www.klockars.net/fvdi.html) is natural supplement for
[SpareMiNT](/wiki/SpareMiNT "wikilink") based setups, especially on
[ARAnyM](http://aranym.sourceforge.net/)/[AFROS](http://aranym.sourceforge.net/afros.html)
where it offers accelerated blitting capabilities. It is also the only
supported and developed [VDI](/wiki/VDI "wikilink") so far.

How to access the CVS
---------------------

``` bash
cvs -d :pserver:anoncvs@klockars.net:/home/cvs login
#(no password)
cvs -d :pserver:anoncvs@klockars.net:/home/cvs co fvdi
```

Browse the CVS repository
-------------------------

The CVS repository can be browsed
[online](http://www.klockars.net/viewvc).

Other CVS repositories
======================

As there is no maintained list of current Atari related repositories on
the net, here is a list compiled by Paul Wratt as of 27-Aug-09. Feel
free to correct / add items.

It is recommeded, when more than one cvs source tree is being worked on
to use the following format for ALL cvs commands

``` bash
cvs -d:pserver:anoncvs@cvs.someserver.net:/_PATH_TO_CVS_ROOT/ login
cvs -z3 -d:pserver:anoncvs@cvs.someserver.net:/_PATH_TO_CVS_ROOT/ _COMMAND_
```

This means not setting a CVSROOT environment variable and using relative
pathing. A reminder is needed because "login" is required so that cvs
know which server it is supposed to be working with, otherwise cvs will
use the last login source. This is the main reason (besides deleteing
folders) for using svn over cvs. By using the initial server connection
string in its version control structure, only "simple" commands need be
issued ("svn update", "svn commit -m \_message\_")

[aDebug (debugger)](http://adebug.svn.sourceforge.net/viewvc/adebug/)
---------------------------------------------------------------------

``` bash
svn co https://adebug.svn.sourceforge.net/svnroot/adebug adebug
```

[CAT (internet mailer/newsreader)](http://sparemint.atariforge.net/cgi-bin/cvsweb/?cvsroot=CAT)
-----------------------------------------------------------------------------------------------

``` bash
export CVSROOT=":pserver:cvsanon@sparemint.org:/cat"
cvs login
# When prompted, enter: cvsanon
cvs checkout cat
```

[GIM (Gem Instant Messenger - AIM)](http://gim.atari-source.org/development.php)
--------------------------------------------------------------------------------

``` bash
export CVSROOT=":pserver:anonymous@cvs.atari-source.org:/var/cvs"
cvs login
# When prompted, simply press return
cvs -z3 co gim
```

[Highwire (web browser)](http://atariforge.net/cgi-bin/cvsweb/highwire/?cvsroot=Atariforge)
-------------------------------------------------------------------------------------------

``` bash
export CVSROOT=":pserver:cvsanon@atariforge.net:/atariforge"
cvs login
# When prompted, enter: cvsanon
cvs checkout highwire
```

[tos.hyp](http://sparemint.atariforge.net/cgi-bin/cvsweb/?cvsroot=Tos-Hyp) (complete TOS compatible info in [UDO](http://www.udo-open-source.org/) src)
-------------------------------------------------------------------------------------------------------------------------------------------------------

``` bash
cvs -z3 -d:pserver:cvsanon@sparemint.org:/tos-hyp login
# When prompted, enter: cvsanon
cvs -z3 -d:pserver:cvsanon@sparemint.org:/tos-hyp co tos-hyp
```

[ARAnyM (Atari Running on Any Machine)](http://www.sophics.cz/cgi-bin/viewvc.cgi/aranym/)
-----------------------------------------------------------------------------------------

``` bash
git clone git://git.code.sf.net/p/aranym/code aranym-code
```

[clocky (time and date for MiNT/ARAnyM)](http://www.sophics.cz/cgi-bin/viewvc.cgi/clocky/)
------------------------------------------------------------------------------------------

``` bash
cvs -d:pserver:anoncvs@cvs.sophics.cz:/var/repos login
# (no password)
cvs -z3 -d:pserver:anoncvs@cvs.sophics.cz:/var/repos co -P clocky
```

[Macros.S (DevPac (Assembler) Macro library)](http://removers.cvs.sourceforge.net:/viewvc/removers/)
----------------------------------------------------------------------------------------------------

``` bash
cvs -d :pserver:anonymous@removers.cvs.sourceforge.net:/cvsroot/removers login
# (no password)
cvs -d :pserver:anonymous@removers.cvs.sourceforge.net:/cvsroot/removers co macros.s
```

[Draconis ((now free) internet stack and apps for ST/Falcon)](http://draconisatari.cvs.sourceforge.net:/viewvc/draconisatari/)
------------------------------------------------------------------------------------------------------------------------------

``` bash
cvs -d :pserver:anonymous@draconisatari.cvs.sourceforge.net:/cvsroot/draconisatari login
# (no password)
cvs -d :pserver:anonymous@draconisatari.cvs.sourceforge.net:/cvsroot/draconisatari co src
```

[Draconis Modules (modules for Draconis)](http://draconisatari.cvs.sourceforge.net:/viewvc/draconisatari/)
----------------------------------------------------------------------------------------------------------

``` bash
cvs -d :pserver:anonymous@draconisatari.cvs.sourceforge.net:/cvsroot/draconisatari login
# (no password)
cvs -d :pserver:anonymous@draconisatari.cvs.sourceforge.net:/cvsroot/draconisatari co modules
```

[EmuTOS (free TOS (ROM) replacement)](http://emutos.cvs.sourceforge.net:/viewvc/emutos/)
----------------------------------------------------------------------------------------

``` bash
git clone git://git.code.sf.net/p/emutos/code emutos
```

[GEM Remote (control MiNT/TOS remotly from Linux/CYGWIN)](http://removers.cvs.sourceforge.net:/viewvc/removers/)
----------------------------------------------------------------------------------------------------------------

``` bash
cvs -d :pserver:anonymous@removers.cvs.sourceforge.net:/cvsroot/removers login
# (no password)
cvs -d :pserver:anonymous@removers.cvs.sourceforge.net:/cvsroot/removers co gem_remote
```

[LDG (GEM Dynamic Libraries for MiNT/TOS)](http://ldg.cvs.sourceforge.net:/viewvc/ldg/)
---------------------------------------------------------------------------------------

``` bash
cvs -d :pserver:anonymous@ldg.cvs.sourceforge.net:/cvsroot/ldg login
# (no password)
cvs -d :pserver:anonymous@ldg.cvs.sourceforge.net:/cvsroot/ldg co ldg
```

[mxPlay (plugable mod player for MiNT/Falcon)](http://mxplay.cvs.sourceforge.net:/viewvc/mxplay/)
-------------------------------------------------------------------------------------------------

``` bash
cvs -d :pserver:anonymous@mxplay.cvs.sourceforge.net:/cvsroot/mxplay login
# (no password)
cvs -d :pserver:anonymous@mxplay.cvs.sourceforge.net:/cvsroot/mxplay co mxplay
```

[Windom v2 (GEM programming library for MiNT/TOS)](http://windom.cvs.sourceforge.net:/viewvc/windom/windom)
-----------------------------------------------------------------------------------------------------------

``` bash
cvs -d :pserver:anonymous@windom.cvs.sourceforge.net:/cvsroot/windom login
# (no password)
cvs -d :pserver:anonymous@windom.cvs.sourceforge.net:/cvsroot/windom co windom
```

[Windom v2 Documentation (GEM programming library for MiNT/TOS)](http://windom.cvs.sourceforge.net:/viewvc/windom/htdocs)
-------------------------------------------------------------------------------------------------------------------------

``` bash
cvs -d :pserver:anonymous@windom.cvs.sourceforge.net:/cvsroot/windom login
# (no password)
cvs -d :pserver:anonymous@windom.cvs.sourceforge.net:/cvsroot/windom co htdocs
```

[Windom v2 Extensions (GEM programming library for MiNT/TOS)](http://windom.cvs.sourceforge.net:/viewvc/windom/extensions)
--------------------------------------------------------------------------------------------------------------------------

``` bash
cvs -d :pserver:anonymous@windom.cvs.sourceforge.net:/cvsroot/windom login
# (no password)
cvs -d :pserver:anonymous@windom.cvs.sourceforge.net:/cvsroot/windom co extensions
```

[z-tools (various tools by Zorro)](http://z-tools.svn.sourceforge.net/viewvc/z-tools/)
--------------------------------------------------------------------------------------

``` bash
svn co https://z-tools.svn.sourceforge.net/svnroot/z-tools z-tools
```

[zDesk (desktop replacement)](http://atariforge.org/gf/project/zdesk/)
----------------------------------------------------------------------

``` bash
svn co http://atariforge.org/svn/zdesk
```
