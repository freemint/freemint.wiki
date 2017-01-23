# Headless MiNT on the m548x ColdFire evaluation boards

MiNT is supported "headless" (without a graphics card/video display) on the m548x evaluation boards that were available from FreeScale. These boards can use MiNT from a serial ASCII console or through a networked terminal (i.e. an ssh connection).

Originally providing 64Mb of SDRAM (usable as 14 MB ST RAM and 46 MB Alternate RAM, 2 MBytes are used by the firmware), and an (up to) 200 MHz ColdFire microcontroller, these machines provide a pretty fast TOS/MiNT environment.

## What do you need?

* the machine, obviously
* a cross compiling environment (using either Vincent's m68k-atari-mint toolchain or an m68k-elf toolchain)
* BaS_gcc (available here: http://www.atariforge.org/gf/project/firebee/scmsvn/?action=browse&path=%2Ftrunk%2FBaS_gcc%2F). This is the firmware 
* EmuTOS (from the usual place: https://sourceforge.net/projects/emutos/files/emutos/)
* a BDM device (used to program the on-board ColdFire flash chip)

## Building the Software
### BaS_gcc
Download and compile BaS_gcc:

    svn co http://atariforge.org/svn/firebee/trunk/BaS_gcc   
    cd BaS_gcc
    make m5484lite

This should give you a m5484lite/bas.s19 Motorola S-Record file that you need to bring to flash somehow. This is where you need the BDM device. FreeScale sold the evaluation boards with a P&E BDM adapter which is perfectly suitable (using the CFFLASHER from FreeScale or the open source BDM tools available from SourceForge).

### EmuTOS

Download and compile EmuTOS:

    git clone git://git.code.sf.net/p/emutos/code
    cd emutos
    make m548x-bas

You should now have a new file, emutos-m548x-bas.s19. Flash it. On reboot, you should now see the EmuTOS shell prompt on a serial terminal connected to the first serial port of the board.

### MiNT

Get MiNT sources:
    
    git clone https://github.com/freemint/freemint.git

Prepare the source tree for the m548x MiNT flavour (change sys/KERNELDEFS):

    ifeq ($(kernel),col)
    ...
    KERNELDEFS = -DM68040 -DNO_FAKE_SUPER -DC_ONLY -DPCI_BIOS -DNO_AKP_KEYBOARD

Compile:

    cd ../freemint/sys
    M68K_ATARI_MINT_CROSS=yes make col
    m68k-atari-mint-strip .compile_col/mintv4e.prg
    cp .compile_col/mintv4e.prg <auto folder of your CompactFlash card>

Setup a bash executable somewhere and point MINT.CNF there (INIT=...). You should now be able to boot straight into MiNT.

