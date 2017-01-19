---
title: Widget:Ohloh Project
permalink: wiki/Widget:Ohloh_Project/
layout: wiki
---

<noinclude>\_\_NOTOC\_\_ This widget allows you to add **[Ohloh Project
Widgets](http://www.ohloh.net/projects/FreeMiNT/widgets)** to your wiki
page.

It was created by [Sergey Chernyshev](mediawikiwiki:User:Sergey_Chernyshev "wikilink").

To insert this widget, use the following code:

`{{#widget:``|id=mediawiki-widgets|type=thin_badge}}`

Requires **[MediaWiki Widget
Extension](http://www.mediawiki.org/wiki/Extension:Widget#Installation)**
to be installed.

Parameters
----------

-   **id** is a number or string in project profile page URL
-   **type** is a one of the following:
    -   **users** - users voting button
        -   use optional **style** parameter to change the style of the
            voting button (**gray**, **red**, **green**, **blue**,
            **rainbow**)
    -   **thin\_badge** (default) - Thin Badge
    -   **partner\_badge** - Partner Badge
    -   **languages** - Languages summary
    -   **cocomo** - Cocomo cost summary
    -   **factoids** - Project Factoids
    -   **basic\_stats** - Project Stats

Sample result
-------------

### Voting button

`{{#widget:``|id=FreeMiNT|type=users|style=green}}`

{{\#widget:|id=FreeMiNT|type=users|style=green}}

`{{#widget:``|id=FreeMiNT|type=users|style=blue}}`

{{\#widget:|id=FreeMiNT|type=users|style=blue}}

`{{#widget:``|id=FreeMiNT|type=users|style=red}}`

{{\#widget:|id=FreeMiNT|type=users|style=red}}

`{{#widget:``|id=FreeMiNT|type=users|style=rainbow}}`

{{\#widget:|id=FreeMiNT|type=users|style=rainbow}}

`{{#widget:``|id=FreeMiNT|type=users|style=gray}}`

{{\#widget:|id=FreeMiNT|type=users|style=gray}}

`{{#widget:``|id=FreeMiNT|type=users|style=}}`

{{\#widget:|id=FreeMiNT|type=users|style=}}

### Thin Badge

`{{#widget:``|id=FreeMiNT|type=thin_badge}}`

{{\#widget:|id=FreeMiNT|type=thin\_badge}}

### Partner Badge

`{{#widget:``|id=FreeMiNT|type=partner_badge}}`

{{\#widget:|id=FreeMiNT|type=partner\_badge}}

### Languages summary

`{{#widget:``|id=FreeMiNT|type=languages}}`

{{\#widget:|id=FreeMiNT|type=languages}}

### Cocomo cost summary

`{{#widget:``|id=FreeMiNT|type=cocomo}}`

{{\#widget:|id=FreeMiNT|type=cocomo}}

### Project Factoids

`{{#widget:``|id=FreeMiNT|type=factoids}}`

{{\#widget:|id=FreeMiNT|type=factoids}}

### Project Stats

`{{#widget:``|id=FreeMiNT|type=basic_stats}}`

{{\#widget:|id=FreeMiNT|type=basic\_stats}} </noinclude><includeonly>

<script type="text/javascript" src="http://www.ohloh.net/projects/<!--{$id|escape:'urlpathinfo'}-->
/widgets/project\_ ?style= "&gt;

</script>
</includeonly>
