---
title: CVS repository
permalink: wiki/CVS_repository/
layout: wiki
---

FreeMiNT Repository
-------------------

[The FreeMiNT repository](http://sparemint.org/cgi-bin/cvsweb/) consists
of the following projects:

-   [fdlibm](http://sparemint.org/cgi-bin/cvsweb/fdlibm/) (maths
    library)
-   [freemint](http://sparemint.org/cgi-bin/cvsweb/freemint/) (incl.
    XaAES)
-   [initscripts](http://sparemint.org/cgi-bin/cvsweb/initscripts/)
    (init scripts - old)
-   [lib](http://sparemint.org/cgi-bin/cvsweb/lib/) (libraries cflib,
    gemlib, gemma)
-   [mintbin](http://sparemint.org/cgi-bin/cvsweb/mintbin/) (tools for
    MiNT - oldish - **stack, flags**)
-   [mintinit](http://sparemint.org/cgi-bin/cvsweb/mintinit/) (init for
    MiNT - old)
-   [mintlib](http://sparemint.org/cgi-bin/cvsweb/mintlib/) (TOS
    compaitble POSIX layer)
-   [phoenix](http://sparemint.org/cgi-bin/cvsweb/phoenix/) (database)
-   [qed](http://sparemint.org/cgi-bin/cvsweb/qed/) (text editor)
-   [smurf](http://sparemint.org/cgi-bin/cvsweb/smurf/) (graphics
    program)
-   [sparemint](http://sparemint.org/cgi-bin/cvsweb/sparemint/) (the
    website, not wiki)
-   [test](http://sparemint.org/cgi-bin/cvsweb/test/) (CVS test)
-   [vlogin](http://sparemint.org/cgi-bin/cvsweb/vlogin/) (virtual
    login - old)
-   [xg](http://sparemint.org/cgi-bin/cvsweb/xg/) (X windows for GEM -
    old)

Nightly Builds
--------------

Certain projects in the FreeMiNT repository are built and uploaded on a
nightly basis, available at [freemint.org](http://freemint.org/). These
include the kernal (and XaAES), the libs **fdlibm, cflib, gemlib, gemma,
and mintlib**.

CVS Access
----------

If you want to contribute to the FreeMiNT projects, you can submit
patches for review and commit to the [FreeMiNT mailing
list](/wiki/FreeMiNT_mailing_list "wikilink"). There you can also apply for
CVS commit access if you intend to do longterm development. Read access
(known as cloning of some other repositories) does not require any
special authorisation.

``` bash
# When prompted, enter: cvsanon
cvs -z5 -d:pserver:cvsanon@sparemint.org:/mint login
cvs -z5 -d:pserver:cvsanon@sparemint.org:/mint co sparemint
```

See Also
--------

The wiki [CVS](/wiki/CVS "wikilink") page.
