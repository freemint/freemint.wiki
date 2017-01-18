Git has a great database.
It can easily be browsed to see what has changed.
The key tool is `git diff`.

### What has changed between EmuTOS 0.9.4 and 0.9.5?
`git diff VERSION_0_9_4 VERSION_0_9_5`

### What has changed between EmuTOS 0.9.4 and 0.9.5, for a single file?
`git diff VERSION_0_9_4 VERSION_0_9_5 -- Makefile`

### What has changed since the 0.9.5 release ?
`git diff VERSION_0_9_5`

Of course, you can use any commit id (SHA1) from "git log" instead of release tags.

You can also achieve the same graphically with gitk, but it is a bit tricky:

1. Start gitk
1. Scroll down to the yellow VERSION_0_9_4 tag, and click on the "Release: 0.9.4 tag" message. Be sure that the selected commit is highlighted in blue.
1. Be sure to not click anywhere, and scroll up to the yellow VERSION_0_9_5 tag. LEFT-click on the "Update VERSION for new release" commit message (not the tag itself).
1. In the popup menu, select the second item: Diff selected -> this
1. You will see the diff on the bottom part