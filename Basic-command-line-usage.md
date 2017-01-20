Here are a few basic command-line usages which will show you immediate benefits of using Git. One of the main features of Git is to include all the project history locally for extremely fast browsing. Most of the
following commands don't make changes, they just extract information from the history.

### If you have not fetched the sources already, get them now.

For developers (read/write):
`git clone git@github.com:freemint/freemint.git`

For anonymous users (read-only):
`git clone https://github.com/freemint/freemint.git`

`cd freemint`

### Show recent commits (detail)
`git log`

Example output:

     commit ee6cccbd5b7325216a3c93c7b3d9bd78250069ee
     Author: Vincent Rivière <vriviere@users.sourceforge.net>
     Date:   Mon Apr 20 11:31:46 2015 +0200
     
     Quick fix to allow building snapshots from Git.
     ...

Commits are sorted in reverse chronological order. For each commit, you
can see the full commit id (a.k.a. SHA1), the author, the date, and the
commit message.

### Show recent commits (one line with branches)
`git log --oneline --decorate --graph`

Example output:

    * ee6cccb (HEAD, origin/master, origin/HEAD, master) Quick fix to allow building snapshots from Git.
    * 84a1dc4 Add dual keyboard support (for Greek/Russian keyboards)
    * fd0a973 Fixed typos (discovered with codespell)
    ...

You can quickly see the whole history. The first column with the stars is actually the graph of the commits as ASCII-art with branches, we will try to keep it as linear as possible. The second column is the abbreviated commit id (7 first digits of the SHA1), Git allows you to use it everywhere instead of the big one. Then the third column is the first line of the commit message.

### Show the details of a commit
`git show ee6cccb`

You can see the whole commit, as a patch file.

### Show the differences between commits
You can use either commit ids, branch names or tags.

Examples:

What changed since last release?

`git diff VERSION_0_9_4`

What changed since last release, for a single file?

`git diff VERSION_0_9_4 -- bios/bios.c`

Diff between 2 random commits

`git diff 6fefb26 29b83b9`

### Show who last modified each line of a file (invaluable!)
`git blame readme.txt`

    ...
    36d41f38 (Vincent Rivière 2012-02-29 00:24:29 +0000  5)
    8243d289 (Vincent Rivière 2013-02-13 23:33:52 +0000  6) If you want to read more about EmuTOS, please look into those files:
    3f7124d3 (Martin Döring   2001-11-01 18:40:52 +0000  7)
    a43ddb53 (Thomas Huth     2005-05-30 12:41:17 +0000  8) doc/announce.txt - Introduction and general description

### Export the sources as tar or zip archive:
`git archive -o emutos.tar.gz HEAD`

Then if you have modified some files in your working directory:

### Show the status of all modified files (modified / added / deleted)
`git status`

### Show your uncommitted changes
`git diff`

### Drop your uncommitted changes (dangerous!)
`git reset --hard`

And most important:

### Show help

Show most useful commands
`git help`


Show all commands

`git help -a`

Get help for a specific command

`git help diff`

Bonus:

### Show the history of a file (with move/rename detection!)
`git log --oneline --summary --follow -- include/gsxdefs.h`

And finally, a few commands to update your local repository with new commits from github:

### Get new commits only (this will *not* modify the sources in your working directory)
`git fetch`

Then you can use `git log` to see what changed on github

### Get new commits from SourceForge *and* modify your working directory
`git pull`

This may cause conflicts with your locally committed or uncommitted changes