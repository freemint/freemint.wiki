---
title: PATH
permalink: wiki/PATH/
layout: wiki
---

The environment variable **$PATH** contains the full path to the
location where the binarys are kept. It can contain more than one path,
sperated by a colon ( : ). A regular users $PATH should look something
like this:

``` bash
echo $PATH
/bin/:/usr/bin:/usr/local/bin
```

A $PATH for root is a bit different. For security reasons it contains
more than the one from a regular user.

``` bash
echo $PATH
/bin/:/usr/bin:/usr/local/bin:/sbin:/usr/sbin:/usr/local/sbin
```
