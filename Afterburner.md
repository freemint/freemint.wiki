---
title: Afterburner
permalink: wiki/Afterburner/
layout: wiki
tags:
 - Platforms
---

-   The toolkit driver must run before FreeMiNT.
-   You can enable the data- and instruction-caches, but be sure to
    disable copyback mode. Copyback mode can safely be enabled when
    FreeMiNT has booted.
-   If you plan to use TOS GEM or any other AES, you must also run NVDI
    before mint.prg, but after the toolkit driver.
-   FPU emulator - must run **after** mint.prg.
-   Eclipse graphics card - fVDI must run before mint.prg. NVDI must
    also be used, start it after fVDI but before mint.prg. Memory
    protection does not work.

