---
title: PWD
permalink: wiki/PWD/
layout: wiki
---

**PWD** and environment variable **$PWD** are related to each other.
While **pwd** is a unix command, you have to call it each time you want
to know where you are on the filesystem, **$PWD** holds the data all the
time in a variable you can use in [$PS1]($PS1 "wikilink") or any other
programm which use it. See examples below.

``` bash
ragnar@gareth:~/cvs/sparemint/freemint$ pwd
/home/ragnar/cvs/sparemint/freemint
```

``` bash
ragnar@gareth:~/cvs/sparemint/freemint$ echo $PWD
/home/ragnar/cvs/sparemint/freemint
```
