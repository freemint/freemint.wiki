---
title: Wikitools
permalink: wiki/Wikitools/
layout: wiki
---

Preface
-------

The two awk-scripts w2u.awk and u2w.awk provide the possibility to
convert documents written for udo from and to the wiki-language.

Installation
------------

Copy the files listed below (except w2u.ui) into a directory in $PATH or
your local directory. The include-file w2u.ui is first searched in the
local directory, then in $HOME/wiki. Copy the Makefile to your local
directory.

### Files

-   **u2w.awk** Convert from udo to wiki
-   **w2u.awk** Convert from wiki to udo
-   **u2w** Shell-script to call u2w.awk
-   **w2u** Shell-script to call w2u.awk
-   **getxml** Retrieve xml-source from the wiki
-   **makenodes** Create nodes- and label-list
-   **Makefile** see below
-   **w2u.ui** Includefile needed for the udo-output by w2u.awk,
    contains some macros and

udo-specific settings.

Usage
-----

### retrieving wiki-source

Download the xml-file from the wiki using <tt>

    getxml <Chapter>

</tt>

To download the MiNT-usermanual for example enter: <tt>

    getxml User_manual

</tt>

This will produce the file <tt>

    User_manual.xml

</tt> in your local directory.

### Convert from wiki to udo

You get udo-source from wiki-xml by entering <tt>

    awk -f w2u.awk <wiki-source>

</tt> or simply <tt>

    w2u <wiki-source>

</tt>

The output-filename will have the same base as the source with the
extension .wu.

For example to convert the MiNT-usermanual to udo enter: <tt>

    awk -f w2u.awk User_manual.xml

</tt>

This will produce the file

<tt>

    User_manual.wu

</tt>

Now you can convert this using udo to any format you need.

### Convert from udo to wiki

You get wiki-source from udo-source by entering <tt>

    awk -f u2w.awk <udo-source>

</tt> or simply <tt>

    u2w <udo-source>

</tt>

The output-filename will have the same base as the source with the
extension .wik.

To convert the MiNT-usermanual to wiki enter:

<tt>

    awk -f u2w.awk User_manual.wu

</tt>

This produces <tt>

    User_manual.wik

</tt>

which can be imported into the wiki by copy/paste.

If you want local links for nodes and labels in the wiki-output you need
to create a file <tt>

    <udo-source>.n

</tt> which contains a list of all nodes and labels.

You can create this file by running <tt>

    egrep "(^!(sub)*node|^!label)" <udo-source> ><udo-source>.n

</tt>

or run

<tt>

    makenodes <udo-source>

</tt>

### Using the Makefile

Type <tt>

    make <name>.<ext>

</tt> to produce the output-format you want. Example: <tt>

    make User_manual.html

</tt> will produce User\_manual.html from User\_manual.xml,
User\_manual.wu, or User\_manual.u.

Environment
-----------

Coverage
--------

Both tools only cover a small subset of their input-language, so it's up
to the user to not use anything that's not supported.

### Coverage of udo-syntax

#### udo-Comments

Lines that start with a '\#' are comments. They are converted into <tt>

    <!--# <text> -->

</tt>

### Coverage of wiki-syntax

#### Wiki-Comments

The html-commentmarks <tt>

    <!--, -->

</tt> are removed from the wiki-source. If you want to add a comment to
the wiki-source type: <tt>

    <!--# <your comment> -->

</tt> so your comment will be a comment in udo-source and will not get
lost or cause errors. Only one-line-comments are possible.

#### What should be avoided in wiki

-   Using links as headlines is a ba idea, because udo places the link

itself in the TOC not the link-text.

-   Using brackets in a link-text is not reccommended, because they may
    confuse udo and the converter.
-   definition lists don't work because awk kills any leading ';' from
    the input-stream.

#### What should be avoided in udo

The converter emits a warning for any unknown udo-command it encounters.

External links
--------------

Both converters use the URL given in the base-statement, which is for
wiki: <tt>

    <base>URL</base>

</tt>

and for udo: <tt>

    #! base URL

</tt> at the start of the document.

Known bugs
----------

-   When repeatetly converting back and forth, the bold-environment may
    not always be correct (as well as other things).

Download
--------

See also
--------

awk, [udo](http://man.udo-open-source.org/de/), egrep, wget

Conclusion
----------

The combination udo/awk is too limited (or my skills are) to make a
complete converter, so this is probably the last version.
