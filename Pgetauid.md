---
title: Pgetauid
permalink: wiki/Pgetauid/
layout: wiki
tags:
 - Coding
 - New MiNT system calls
---

### Pgetauid()

**LONG Pgetauid(VOID)**

|                  |                                                                                                                                                                       |
|------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|                  | **Pgetauid()** returns the audit user *id* for the calling process.                                                                                                   |
|                  |                                                                                                                                                                       |
| **Opcode**       | 325 (0x0145)                                                                                                                                                          |
|                  |                                                                                                                                                                       |
| **Availability** | Available when a **'MiNT**' cookie with a version of at least 1.11 exists.                                                                                            |
|                  |                                                                                                                                                                       |
| **Binding**      | ``` asm                                                                                                                                                               
  move.w #$0145,-(sp)                                                                                                                                                    
  trap #1                                                                                                                                                                
  addq.l #2,sp                                                                                                                                                           
  ```                                                                                                                                                                    |
|                  |                                                                                                                                                                       |
| **Return Value** | **Pgetauid()** returns the *auid* on success or a negative GEMDOS error code otherwise.                                                                               |
|                  |                                                                                                                                                                       |
| **Comments**     | Audit *id* never changes once set to != 0 and can therefore be used to determine what *id* was originally attributed to the user at the begin of the current session. |
|                  |                                                                                                                                                                       |
| **See Also**     | \[**[Psetauid](/wiki/Psetauid "wikilink")()**, **[Pgetuid](Pgetuid "wikilink")()**, **[Pgetreuid](Pgetreuid "wikilink")()**                                                 |


