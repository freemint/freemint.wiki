---
title: Dreadlabel
permalink: wiki/Dreadlabel/
layout: wiki
tags:
 - Coding
 - New MiNT system calls
---

### Dreadlabel()

**LONG Dreadlabel( *name, label, namelen* )**

'''char *\*name*;

char *\*label*;

WORD *namelen*;

'''

|                  |                                                                                                        |
|------------------|--------------------------------------------------------------------------------------------------------|
|                  | **Dreadlabel()** retrieves label from the specified filesystem.                                        |
|                  |                                                                                                        |
| **Opcode**       | 338 (0x0152)                                                                                           |
|                  |                                                                                                        |
| **Availability** | Available when a **'MiNT**'cookie with a version of at least 1.12 exists.                              |
|                  |                                                                                                        |
| **Parameters**   | ***name*** is a path relativeto the root filesystem (U:\\) pointing to the diskto read the label from. 
                                                                                                          
  ***label*** is a pointer to a memory buffer where the labelis supposed to be written to.                
                                                                                                          
  ***namelen*** is the length of the buffer pointedto by ***label***.                                     |
|                  |                                                                                                        |
| **Binding**      | ``` asm                                                                                                
  move.w namelen,-(sp)                                                                                    
  pea label                                                                                               
  pea name                                                                                                
  move.w #$0152,-(sp)                                                                                     
  trap #1                                                                                                 
  lea $0c(sp),sp                                                                                          
  ```                                                                                                     |
|                  |                                                                                                        |
| **Return Value** | **Dreadlabel()** returns **E\_OK** on success or a negative GEMDOS error code otherwise.               |
| **Comments**     | Not all filesystems understand the concept of a disk label.                                            |
|                  |                                                                                                        |
| **See Also**     | **[Dwritelabel](/wiki/Dwritelabel "wikilink")()**                                                            |


