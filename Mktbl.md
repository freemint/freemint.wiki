---
title: Mktbl
permalink: wiki/Mktbl/
layout: wiki
tags:
 - Tools
---

Make a keyboard translation table out of the given [source
file](/wiki/Keyboard.tbl "wikilink"). The source file must consist of text
lines. A text line must either begin with a semicolon (;), or contain
one of two directives:

``` asm
dc.b - begins a sequence of bytes
dc.w - begins a sequence of words
```

The data may be given as hex numbers (in either asm or C syntax), dec
numbers or ASCII characters. A hex number begins with $ or 0x, (e.g.
$2735 or 0x2735), an ASCII character is quoted (e.g. 'a'), and a dec
number has no prefix (e.g. 1 or 48736 is fine). If a number exceeds the
desired limit, e.g. when you do

``` asm
dc.b 100000
```

Only the lowest eight (or sixteen in case of dc.w) of such a number will
be taken into account, and a warning message is printed.

The data may be separated with commas or semicolons.

**Examples:**

``` asm
; This is a comment
dc.b 'a',$00,0x55,76
dc.w $2334,4,0x12,'d'
```
