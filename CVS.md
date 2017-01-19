---
title: CVS
permalink: wiki/CVS/
layout: wiki
---

FreeMiNT CVS
============

The FreeMiNT CVS repository contains the following projects:

-   **FreeMiNT/XaAES** - the kernel and AES.
    -   [Disk and filesystem
        tools](/wiki/Disk_and_filesystem_tools "wikilink")
    -   [TosWin2](/wiki/TosWin2 "wikilink")
    -   [HypView](/wiki/HypView "wikilink")
-   **Libraries**
    -   **[mintlib](mintlib "wikilink")** - MiNT's "libc".
    -   **[FDLIBM](/wiki/FDLIBM "wikilink")** - MiNT's "libm".
    -   **[GEMlib](http://arnaud.bercegeay.free.fr/gemlib/)** - AES and
        VDI bindings.
    -   **[GEMma](/wiki/GEMma "wikilink")** - GEM dialog library as shared
        library (SLB).
    -   **[CFLib](/wiki/CFLib "wikilink")** - GEM dialog library/toolkit.
-   **Tools**
    -   **[mintbin](mintbin "wikilink")** - MiNT helper tools; mainly
        outdated (not needed anymore) but two of them are still valid:
        [stack](stack "wikilink") and [flags](flags "wikilink").
    -   **[Phoenix](/wiki/Phoenix "wikilink")** - relational database.
    -   **[qed](qed "wikilink")** - text editor.
    -   **[Smurf](/wiki/Smurf "wikilink")** - image processing.
    -   **[vlogin](vlogin "wikilink")** - graphical login for MiNTOS.
        Incomplete and apparently abandoned.
    -   **[xg](xg "wikilink")** - X-server for MiNT. Runs X-applications
        in GEM windows.

How to access the CVS
---------------------

With anonymous CVS access you can get or update the current FreeMiNT
branch, or you can trace down any change or checkout old versions of any
file.

If you would like to help develop FreeMiNT, you can get write access to
the CVS repository and then you are able to commit changes directly to
the current FreeMiNT branch.

How to access the CVS repository:

-   You need a computer with an installed cvs version
-   You need online internet access to the FreeMiNT CVS server

The CVS server is accessed through the "pserver" method. Best take a
look into the CVS online manual for more informations.

Now open a shell and type:

``` bash
export CVSROOT=:pserver:cvsanon@sparemint.org:/mint
 cvs login
# (Logging in to cvsanon@sparemint.org)
# CVS password: 
```

Now type 'cvsanon' as password. If all is ok you get a prompt without
any additional message. If something goes wrong you get an error
message.

Now you can checkout a working copy of the current FreeMiNT branch with:

``` bash
cvs checkout freemint
```

or update an older working copy with:

``` bash
cvs update -d -P
```

If you want to checkout the 1.16 branch just type:

``` bash
cvs co -r branch-1_16 -d branch-1.16 freemint
```

For more informations please look first at the [CVS online
manual](http://cvsbook.red-bean.com/).

Browse the CVS repository
-------------------------

The CVS repository can be browsed
[online](http://sparemint.org/cgi-bin/cvsweb/).

Automated ChangeLogs and Statistics
-----------------------------------

Complete GNU style ChangeLog (auto generated from cvs2cl every day):

-   [freemint
    1.15.10](http://sparemint.org/cvs/ChangeLog.freemint.1.15.10)
-   [freemint branch
    1.15](http://sparemint.org/cvs/ChangeLog.freemint.branch-1_15)
-   [freemint -current](http://sparemint.org/cvs/ChangeLog.freemint)

<!-- -->

-   [mintlib 0.56](http://sparemint.org/cvs/ChangeLog.mintlib.0.56)
-   [mintlib -current](http://sparemint.org/cvs/ChangeLog.mintlib)

<!-- -->

-   [lib](http://sparemint.org/cvs/ChangeLog.lib)
-   [QED](http://sparemint.org/cvs/ChangeLog.qed)
-   [vlogin](http://sparemint.org/cvs/ChangeLog.vlogin)
-   [xg](http://sparemint.org/cvs/ChangeLog.xg)
-   [Smurf](http://sparemint.org/cvs/ChangeLog.smurf)
-   [Phoenix](http://sparemint.org/cvs/ChangeLog.phoenix)

CVS statistics of the repository (auto generated from cvstat.pl every
day):

-   [freemint](http://sparemint.org/cvs/statistic-freemint.html)
-   [lib](http://sparemint.org/cvs/statistic-lib.html)
-   [mintlib](http://sparemint.org/cvs/statistic-mintlib.html)
-   [xg](http://sparemint.org/cvs/statistic-xg.html)
-   [Smurf](http://sparemint.org/cvs/statistic-smurf.html)
-   [Phoenix](http://sparemint.org/cvs/statistic-phoenix.html)

SpareMiNT CVS
=============

Whole [SpareMiNT website](http://sparemint.org/sparemint) is placed in
CVS so you can make use [patch](patch "wikilink") and
[diff](diff "wikilink") tools for making changes and send them to
[FreeMiNT mailing list](/wiki/FreeMiNT_mailing_list "wikilink").

How to access the CVS
---------------------

``` bash
# When prompted, enter: cvsanon
cvs -z5 -d:pserver:cvsanon@sparemint.org:/mint login
cvs -z5 -d:pserver:cvsanon@sparemint.org:/mint co sparemint
```

Browse the CVS repository
-------------------------

The CVS repository can be browsed
[online](http://sparemint.atariforge.net/cgi-bin/cvsweb/sparemint).

CVS mailing list
----------------

There is a [CVS mailing
list](https://lists.bobek.cz/mailman/listinfo/cz-bobek-lists-mint-cvs)
available. Subscribe to this list if you want to be notified when the
CVS repository is updated.
