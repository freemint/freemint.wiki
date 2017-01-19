---
title: PS1
permalink: wiki/PS1/
layout: wiki
---

|                                                                   |
|:-----------------------------------------------------------------:|
| <img src="Shell.png" title="TosWin2" alt="TosWin2" width="480" /> |
|            a screenshot of xaaes 1.18-alpha and toswin2           |

PS1 sets the prompt when you are using a console like
[TosWin2](/wiki/TosWin2 "wikilink") or [Conholio](Conholio "wikilink") and the
bash. By default it displays who you are, which computer u are using and
where you are on the filesystem. See the exaple below to display the
settings.

``` bash
echo $PS1
\u@\h:$PWD
```

In this example, the escape sequences **\\u** is the username of the
current user ( ragnar here, see image ), **\\h** is the hostname up to
the first *.* ( here, thorwal.aventurien.lan only thorwal will be
displayed ) and **$[PWD](/wiki/PWD "wikilink")** is the working directory.

The "@", ":" and "&gt;" separates each variable from eacho other and
makes the look easier to understand.

Bash Prompt Escape Sequences
============================

There are a lot of escape sequences offered by the Bash shell for
insertion in the prompt. From the Bash 2.02 man page:

When executing interactively, bash displays the primary prompt PS1 when
it is ready to read a command, and the secondary prompt PS2 when it
needs more input to complete a command. Bash allows these prompt strings
to be customized by inserting a number of backslash-escaped special
characters that are decoded as follows:  
\\a - an ASCII bell character (07)  
\\d - the date in "Weekday Month Date" format (e.g., "Tue May 26")  
\\e - an ASCII escape character (033)  
\\h - the hostname up to the first \`.'  
\\H - the hostname  
\\n - newline  
\\r - carriage return  
\\s - the name of the shell, the basename of $0 (the portion following
the final slash)  
\\t - the current time in 24-hour HH:MM:SS format  
\\T - the current time in 12-hour HH:MM:SS format  
\\@ - the current time in 12-hour am/pm format  
\\u - the username of the current user  
\\v - the version of bash (e.g., 2.00)  
\\V - the release of bash, version + patchlevel (e.g., 2.00.0)  
\\w - the current working directory  
\\W - the basename of the current working directory  
\\! - the history number of this command  
\\\# - the command number of this command  
\\$ - if the effective UID is 0, a \#, otherwise a $  
\\nnn - the character corresponding to the octal number nnn  
\\\\ - a backslash  
−*b**e**g**i**n**a**s**e**q**u**e**n**c**e**o**f**n**o**n* − *p**r**i**n**t**i**n**g**c**h**a**r**a**c**t**e**r**s*, *w**h**i**c**h**c**o**u**l**d**b**e**u**s**e**d**t**o**e**m**b**e**d**a**t**e**r**m**i**n**a**l**c**o**n**t**r**o**l**s**e**q**u**e**n**c**e**i**n**t**o**t**h**e**p**r**o**m**p**t* &lt; *b**r*/&gt;
 - end a sequence of non-printing characters  

