---
title: Setup Unified File System
permalink: wiki/Setup_Unified_File_System/
layout: wiki
---

About Unified Drive
-------------------

-   Give basic facts about FreeMiNT’s U:\\ drive and point user to the
    official documentation for more information. Differentiate
    FreeMiNT’s root drive from Linux’s and explain it is not possible to
    use it as target for copying files.
-   Present a diagram/picture of U:\\ drive with base directories.
    Identify on the diagram newly created links (explain meaning of
    “-&gt;” symbol).

Creating Base Directories
-------------------------

-   Explain how base file system is extracted onto the new ext2
    partition. Provide list of commands to run in reference to the
    donwloaded base directory archive (cp, cd, gzip -d, tar -xvf
    etc...). Provide alternative ways to perform these commands in a
    graphical environment, show screenshots with GEM windows.
-   Let user know that the shell and any extra utilities can now be put
    in /bin, if they were not pre-packaged in the FreeMiNT installation.

Configuring Unix Paths
----------------------

-   Introduce users to what they are about to do in this step.
-   Describe and provide examples on how physical part of UFS is setup
    through SLN comand.
-   Iniform user about FreeMiNT’s ability to include cnf files, so that
    SLN commands can be externalized from the master mint.cnf

Restart and Verify
------------------

-   Inform user that the computer should be reset.
-   Shell installed can be opened in TosWin, and directories can be
    navigated using their unix paths. Explain to users how they can
    navigate to the newly created directories on the ext2 partition
    using a shell. (e.g. cd /<drive>/packages to get to package download
    location)
-   Refer user to the diagram above to compare their U: drive with.
-   Offer troubleshooting advice for when something went wrong and UFS
    does not look OK.

