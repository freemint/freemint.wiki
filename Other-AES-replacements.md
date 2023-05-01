XaAES is the default Application Environment Service (AES) provided with 
each FreeMiNT kernel package, but it is not required. By setting 
**GEM=ROM** in *mint.cnf*, you can use the ROM AES. It will however still 
only run one GEM application at a time, unless it is multi-tasking aware.

### Using [MyAES](http://myaes.lutece.net/)

To use [MyAES](http://myaes.lutece.net/) with the default settings and
installation path, the default *mint.cnf* setting
*init=u:/c/xaaes/xaloader.prg* needs to be changed to
*init=u:/c/gemsys/myaes/myaes.tos MYAES\_PATH=C:\\gemsys\\*, and the
following file structure is needed to get to the desktop.

-   C:\\auto\\mint.prg - the chosen kernel placed last in your *auto*
    folder
-   C:\\mint\\1-18-cur - the default path of a 1.18 kernel distribution
-   C:\\mint\\1-18-cur\\mint.cnf - the FreeMiNT configuration file
-   C:\\gemsys\\myaes - the default path for the MyAES package
-   C:\\gemsys\\myaes\\myaes.tos - the MyAES loader set in *mint.cnf* or
    */etc/getty*
-   C:\\gemsys\\myaes\\myaes.cnf - the MyAES configuration file
-   C:\\gemsys\\myaes\\skins\\default - folder containing the default
    theme used by MyAES

### Using [N.AES](https://www.woller.com/n.aes.html)

To use [N.AES](https://www.woller.com/n.aes.html) with the default
settings and installation path, the default *mint.cnf* setting
*init=u:/c/xaaes/xaloader.prg* needs to be changed to
*init=u:/c/gemsys/n.aes/naes.prg* the following are all that is needed
to get to the desktop.

-   C:\\auto\\mint.prg - the chosen kernel placed last in your *auto*
    folder
-   C:\\mint\\1-18-cur - the default path of a 1.18 kernel distribution
-   C:\\mint\\1-18-cur\\mint.cnf - the FreeMiNT configuration file
-   C:\\n\_aes - the default path for the N.AES package (???)
-   C:\\n\_aes\\naes.prg - the N.AES loader set in *mint.cnf* or
    */etc/getty*
-   C:\\n\_aes\\naes.cnf - the N.AES configuration file (???)

### Using [Geneva](http://www4.pair.com/gribnif/downloads/geneva/)

Does anyone have experience with using Geneva with recent kernels? It
used to work pretty well with 1.15.x.

### Using [oAESis](http://atari-forum.com/viewtopic.php?f=14&t=37345&p=383341&hilit=oAESis#p383341)

Untested, may work with modern FreeMiNT kernels.

---

### Out-of-the-box setups

|        |XaAES      |MyAES      |N.AES      |MagiC     |Geneva     |oAESis   |MultiTOS  |MultiGEM  |
|--------|-----------|-----------|-----------|----------|-----------|---------|----------|----------|
|Emulator|ARAnyM     |ARAnyM     |ARAnyM     |Hatari    |Hatari     |ARAnyM   |ARAnyM    |Hatari    |
|ROM     |1.2.1      |1.2.1      |1.2.1      |1.2.1     |1.2.1      |1.2.1    |1.2.1     |TOS 1.02  |
|Kernel  |1.19       |1.19       |1.19       |N/A       |N/A        |1.19     |1.19      |N/A       |
|VDI     |fVDI       |fVDI       |fVDI       |ROM       |ROM        |fVDI     |fVDI (16b)|ROM       |
|HostFS  |Yes        |Yes        |Yes        |No        |Yes        |Yes      |Yes       |No        |
|Download|[Webpage](https://freemint.github.io/#snapshots)|[Webpage](https://blog.xdelatour.fr/en/gem/les-composants/aes/myaes)|[Webpage](https://blog.xdelatour.fr/en/gem/systemes-complets/n-aes)|[Webpage](https://blog.xdelatour.fr/en/gem/systemes-complets/magic)|[Webpage](https://blog.xdelatour.fr/en/gem/systemes-complets/geneva)|[Webpage](https://blog.xdelatour.fr/en/gem/les-composants/aes/oaesis)|[Webpage](https://blog.xdelatour.fr/en/gem/systemes-complets/multitos)|[Webpage](https://blog.xdelatour.fr/en/gem/systemes-complets/multigem)|

