Currently available drivers for FreeMiNT:

-   [[Device Drivers|Category_Hardware_drivers]]
-   [[Filesystem Drivers|Category_Filesystem_drivers]]
-   [[Network Interface Drivers|Category_Network_drivers]]

FreeMiNT Hardware Compatibility List

|Device driver                  |All     |ST |STe|MegaST|MegaSTe|TT |Falcon|Milan  |Hades|CT2|CT60  |Firebee|ARAnyM  |
|:------------------------------|:-------|:--|:--|:-----|:------|:--|:-----|:------|:----|:--|:-----|:------|:-------|
|[Audio](../Audiodev.xdd)       |audiodev|   |   |      |       |   |      |       |     |   |      |       |        |
|[DSP 56k](../Dsp56k.xdd)       |        |   |   |      |       |   |dsp56k|       |     |   |dsp56k|       |        |
|[Floppy drive](../Flop_raw.xdd)|flop_raw|   |   |      |       |   |      |       |     |   |      |       |        |
|[IPv4 stack](../Inet4.xdd)     |inet4   |   |   |      |       |   |      |       |     |   |      |       |        |
|[MFP](../Mfp.xdd)              |        |mfp|mfp|mfp   |mfp    |mfp|      |mfp_mil|     |   |      |       |        |
|nfexec                         |        |   |   |      |       |   |      |       |     |   |      |       |nfexec  |
|nfstderr                       |        |   |   |      |       |   |      |       |     |   |      |       |nfstderr|
|[Printer port](../Lp.xdd)      |lp      |   |   |      |       |   |      |       |     |   |      |       |        |
|[SCC](../Scc.xdd)              |        |   |   |      |scc    |scc|scc   |       |scc  |   |scc   |       |        |
|[UART](../Uart.xdd)            |        |   |   |      |       |   |      |uart   |     |   |      |       |        |
|[xconout2](../Xconout2.xdd)    |xconout2|   |   |      |       |   |      |       |     |   |      |       |        |

|Network interface         |All     |ST       |STe      |MegaST    |MegaSTe  |TT      |Falcon  |Milan|Hades|CT2|CT60       |Firebee|ARAnyM|
|:-------------------------|:-------|:--------|:--------|:---------|:--------|:-------|:-------|:----|:----|:--|:----------|:------|:-----|
|asix                      |asix    |         |         |          |         |        |        |     |     |   |           |       |      |
|autodial (ppp)            |        |dial     |         |          |         |        |        |     |     |   |           |       |      |
|BIOODMA                   |        |biodma   |         |          |         |        |        |     |     |   |           |       |      |
|[DE600](../De600.xif)     |        |de600    |         |          |         |        |        |     |     |   |           |       |      |
|[EtherNat](../Ethernat.xif)|       |         |         |          |         |        |        |     |     |   |ethernat   |       |      |
|Firebee                   |        |         |         |          |         |        |        |     |     |   |           |fec    |      |
|[nfeth](../Nfeth.xif)     |        |         |         |          |         |        |        |     |     |   |           |       |nfeth |
|[PAM's DMA](../Pamsdma.xif)|       |pamsdma  |         |          |         |        |        |     |     |   |           |       |      |
|[PAM's Net](../Lance.xif) |        |         |         |lance     |         |lance   |        |     |     |   |           |       |      |
|picowifi                  |picowifi|         |         |          |         |        |        |     |     |   |           |       |      |
|[plip](../Plip.xif)       |plip    |         |         |          |         |        |        |     |     |   |           |       |      |
|Riebl                     |        |         |         |riebl     |rieblste |riebltt |        |     |     |   |           |       |      |
|Riebl (fast mem)          |        |         |         |riebl_fast|riebls_fast|      |        |     |     |   |           |       |      |
|Rieblspc                  |        |         |         |rieblspc  |         |        |        |     |     |   |           |       |      |
|rtl8012                   |        |rtl8012st|rtl8012st|rtl8012st |rtl8012st|rtl8012 |        |     |     |   |rtl8012ct60|       |      |
|rtl8139                   |        |         |         |          |         |        |        |     |     |   |rtl8139    |       |      |
|[SCSI/Link](../Scsilink.xif)|      |         |         |          |         |scsilink|scsilink|     |     |   |scsilink   |       |      |
|[slip](../Slip.xif)       |        |         |         |          |         |        |        |     |     |   |           |       |      |
|Svethlana                 |        |         |         |          |         |        |        |     |     |   |svethlan   |       |      |

|AES driver|All     |ST |STe|MegaST|MegaSTe|TT|Falcon|Milan|Hades|CT2|CT60|FireBee|ARAnyM|
|:---------|:-------|:--|:--|:-----|:------|:-|:-----|:----|:----|:--|:---|:------|:-----|
|moose     |moose   |   |   |      |       |  |      |     |     |   |    |       |      |
|moose_w   |moose_w |   |   |      |       |  |      |     |     |   |    |       |      |

|USB controller driver|All     |ST       |STe      |MegaST     |MegaSTe  |TT      |Falcon  |Milan|Hades|CT2|CT60       |Firebee|ARAnyM|
|:--------------------|:-------|:--------|:--------|:----------|:--------|:-------|:-------|:----|:----|:--|:----------|:------|:-----|
|ARAnyM               |        |         |         |           |         |        |        |     |     |   |           |       |aranym|
|Blitz                |blitz   |blitz_st |         |           |         |blitz030|blitz030|     |     |   |           |       |      |
|EHCI                 |        |         |         |           |         |ehci    |ehci    |     |     |   |           |ehci   |      |
|EtherNat             |        |         |         |           |         |ethernat|ethernat|     |     |   |           |       |      |
|Unicorn              |unicorn |         |         |           |         |        |        |     |     |   |           |       |      |

|USB device driver|All     |ST       |STe      |MegaST     |MegaSTe  |TT      |Falcon  |Milan|Hades|CT2|CT60       |Firebee|ARAnyM|
|:----------------|:-------|:--------|:--------|:----------|:--------|:-------|:-------|:----|:----|:--|:----------|:------|:-----|
|Ethernet         |eth     |         |         |           |         |        |        |     |     |   |           |       |      |
|Keyboard         |keyboard|         |         |           |         |        |        |     |     |   |           |       |      |
|Mouse            |mouse   |         |         |           |         |        |        |     |     |   |           |       |      |
|Netusbee         |netusbee|         |         |           |         |        |        |     |     |   |           |       |      |
|Printer          |printer |         |         |           |         |        |        |     |     |   |           |       |      |
|Storage          |storage |         |         |           |         |        |        |     |     |   |           |       |      |
|Tablet           |tablet  |         |         |           |         |        |        |     |     |   |           |       |      |

|fVDI screen driver|All     |ST       |STe      |MegaST     |MegaSTe  |TT      |Falcon  |Milan|Hades|CT2|CT60       |Firebee|ARAnyM|
|:-----------------|:-------|:--------|:--------|:----------|:--------|:-------|:-------|:----|:----|:--|:----------|:------|:-----|
|16 bits           |        |         |         |           |         |        |16_bit  |     |     |   |           |       |      |
|ARAnyM            |        |         |         |           |         |        |        |     |     |   |           |       |aranym|
|bitplane          |bitplane|         |         |           |         |        |        |     |     |   |           |       |      |
|Firebee           |        |         |         |           |         |        |        |     |     |   |           |firebee|      |
|Radeon            |        |         |         |           |         |        |        |     |     |   |           |radeon |      |
|SAGA              |        |saga     |         |           |         |        |        |     |     |   |           |       |      |
|uaegfx            |        |uaegfx   |         |           |         |        |        |     |     |   |           |       |      |

Loadable filesystems

|Filesystem                   |All     |ST |STe|MegaST|MegaSTe|TT|Falcon|Milan|Hades|CT2|CT60|Firebee|ARAnyM|
|:----------------------------|:-------|:--|:--|:-----|:------|:-|:-----|:----|:----|:--|:---|:------|:-----|
|[ARAnyM /host](../Aranym.xfs)|        |   |   |      |       |  |      |     |     |   |    |       |aranym|
|Host                         |        |   |   |      |       |  |      |     |     |   |    |       |hostfs|
|[Linux ext2](../Ext2.xfs)    |ext2    |   |   |      |       |  |      |     |     |   |    |       |      |
|[Minix](../Minix.xfs)        |minix   |   |   |      |       |  |      |     |     |   |    |       |      |
|NFS                          |nfs     |   |   |      |       |  |      |     |     |   |    |       |      |

