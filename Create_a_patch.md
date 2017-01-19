---
title: Create a patch
permalink: wiki/Create_a_patch/
layout: wiki
---

*(From the mailing list. Posting by Vincent Riviére.)*

1. Write a short and precise CVS description for your change.

2. Be sure every modified character in your changes are related to the
goal described previously. Check the tab settings are correct. Check
your changed files use UNIX line endings (not TOS/Windows).

3. Create the patch. Providing you have a 2 directories:

-   **freemint.orig**: original sources
-   **freemint.work**: your work

Go to the parent directory, and do:

``` bash
diff -x CVS -aurN freemint.orig freemint.work > my.patch
```

The **-x CVS** above indicates to exclude the CVS administrative
directories when creating the patch.

4. Check again your patch file. Some text editors can colorize them to
ease reading.

It seems complicated at first, but it is not. This is the standard
process for all the Free projects.
