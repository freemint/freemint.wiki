---
title: Dwritelabel
permalink: wiki/Dwritelabel/
layout: wiki
tags:
 - Coding
 - New MiNT system calls
---

### Dwritelabel()

**LONG Dwritelabel( *name, label* )**

'''char *\*name*;

char *\*label*;

'''

<table>
<tbody>
<tr class="odd">
<td></td>
<td><p><strong>Dwritelabel()</strong> sets a label for the specified filesystem.</p></td>
</tr>
<tr class="even">
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p><strong>Opcode</strong></p></td>
<td><p>339 (0x0153)</p></td>
</tr>
<tr class="even">
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p><strong>Availability</strong></p></td>
<td><p>Available when a <strong>'MiNT</strong>' cookie with a version of at least 1.12 exists.</p></td>
</tr>
<tr class="even">
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p><strong>Parameters</strong></p></td>
<td><p><strong><em>name</em></strong> is a path pointing to the disk to write the label to.<br />
<strong><em>label</em></strong> is a pointer to a memory buffer containing the new label.</p></td>
</tr>
<tr class="even">
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p><strong>Binding</strong></p></td>
<td><pre class="asm"><code>pea label
pea name
move.w #$0153,-(sp)
trap #1
lea $0a(sp),sp</code></pre></td>
</tr>
<tr class="even">
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p><strong>Return Value</strong></p></td>
<td><p><strong>Dwritelabel()</strong> returns <strong>E_OK</strong> on success or a negative GEMDOS error code otherwise.</p></td>
</tr>
<tr class="even">
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p><strong>Caveats</strong></p></td>
<td><p>Prior to MiNT version 1.14.5 this call contained a bug that allowed the label to be changed by all users.</p></td>
</tr>
<tr class="even">
<td><p><strong>Comments</strong></p></td>
<td><p>Not all filesystems understand the concept of a disk label.</p></td>
</tr>
<tr class="odd">
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p><strong>See Also</strong></p></td>
<td><p><strong><a href="Dreadlabel" class="uri" title="wikilink">Dreadlabel</a>()</strong></p></td>
</tr>
</tbody>
</table>


