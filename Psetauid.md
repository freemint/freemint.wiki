---
title: Psetauid
permalink: wiki/Psetauid/
layout: wiki
tags:
 - Coding
 - New MiNT system calls
---

### Psetauid()

**LONG Psetauid(*auid*)**

**WORD *auid*;  
**

|                  | **Psetauid()** sets the audit user *id* for the calling process.                                                                                                                                                                                    |
|------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|                  |                                                                                                                                                                                                                                                     |
| **Opcode**       | 326 (0x0146)                                                                                                                                                                                                                                        |
|                  |                                                                                                                                                                                                                                                     |
| **Availability** | Available when a **'MiNT**' cookie with a version of at least 1.11 exists.                                                                                                                                                                          |
|                  |                                                                                                                                                                                                                                                     |
| **Parameters**   | *auid* specifies the new audit user id for the calling process.                                                                                                                                                                                     |
|                  |                                                                                                                                                                                                                                                     |
| **Binding**      | ``` asm                                                                                                                                                                                                                                             
   move.w auid,-(sp)                                                                                                                                                                                                                                   
   move.w #$0146,-(sp)                                                                                                                                                                                                                                 
   trap   #1                                                                                                                                                                                                                                           
   addq.l #4,sp                                                                                                                                                                                                                                        
  ```                                                                                                                                                                                                                                                  |
|                  |                                                                                                                                                                                                                                                     |
| **Return Value** | **Psetauid()** returns new *auid* on success or a negative GEMDOS error code otherwise.                                                                                                                                                             |
|                  |                                                                                                                                                                                                                                                     |
| **Comments**     | Audit *id* never changes once set to != 0 (because **Psetauid()** only allows to change the *id* when it is equal to 0) and can therefore be used to determine what *id* was originally attributed to the user at the begin of the current session. |
|                  |                                                                                                                                                                                                                                                     |
| **See Also**     | \[**[Pseteuid](/wiki/Pseteuid "wikilink")()**, **[Pgetauid](Pgetauid "wikilink")()**, **[Psetuid](Psetuid "wikilink")()**, **[Psetreuid](Psetreuid "wikilink")()**                                                                                        |


