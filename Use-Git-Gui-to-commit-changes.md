The process of committing changes to github is quite different with Git than with CVS. Fortunately, the `Git Gui` tool is very nice and allows to commit your changes easily and safely. I advise beginners to use `Git Gui` to commit changes, because the command-line interface to do the same operations is much more obscure.

First, let's do a quick tour about `Git Gui`.

### Start Git Gui
- On Linux, cd to your local repository and type `git gui`
- On Windows, run `Git Gui` from the start menu and open your repository

### Before looking at Git Gui itself, let's look at the first menu: Repository.

- `Git Bash` opens a new bash prompt (useful on Windows)
- `Visualize master's history`: Runs the gitk tool. At the top, you can see the history just like `git log`. When you click a commit, you immediately see the details of the modifications in the bottom part. This tool is invaluable to display changes in the sources.

### Now we must understand a few concepts.

The commit process was quite simple with CVS, but it is more complicated with Git because it has been split into 3 parts:
- put changes to the index (locally)
- commit the index (locally)
- push the new commits to github

What is the index?

It is also called "cache" or "staging area". It is an intermediate area used to store changes before commit. The main idea is that you don't need do commit all your changes: you can commit only a few of your modified files, or even commit *a few lines* of modified files. Thus the index eases a lot to divide your work into several clean commits, while keeping a few lines uncommitted (additional traces, etc.).

Why commit locally then push remotely?

Because Git is a distributed VCS. You don't need network access to work normally. You can browse the history and commit your work even without network (on the train, etc.). You can do several commits locally. You can even rework them multiple times, if you like. Then, when everything is clean locally and you have network access, you can push your commits to github.

### Let's back to the Git Gui window. It is composed of 4 parts.
Everything will be clear now.

I assume that you have a few modified files on your working directory.

In the **top-left area (orange)**, you can see the files which are modified in your working directory, but not put into the index yet. If you click a file, then you will see the changes in the top-right area. You actually only see the changes between your working directory and the index.

It is a shame, but when you right click on a file in the top-left area, there is no context menu. To see the options, you need to go to the Commit menu. "Index" (Ctrl+T) moves the current file to the index.

However, if you right click in the **top-right area**, there is a contextual menu to work with parts of the file. You can choose `Index section` to put the block between @@ into the index.You can even select a few modified lines, right click and select `Index lines` to put only those lines into the index.

In the **bottom-left area (green)**, you can see the index. The UI is similar. You can click a file, go to the Commit menu, and select `Unindex` (Ctrl+U) from there, if you like.

In the **bottom-middle area**, there are a few buttons. `Rescan` (F5) actualizes the screen if you have modified something externally on the disk.

`Stage changed` (Ctrl+I) puts all the changes from your working directory into the index. You can use this button when you know that you want to commit all your local changes.

`Commit` (Ctrl+Return) commits all the changes you have put into the index. You have to type a commit message in the text box, first.

And finally, `Push` publishes all your previous commits to github. In the dialog box, just keep default options: source branch is `master`, remote branch is `origin`.

This tool is very handy, because you can see visually what you are committing. This shows you precisely what you are doing, avoiding mistakes.