I already told you that it was easier to commit your work using a graphical tool such as Git Gui. Now I'm going to tell you a few more advanced information about the commit process, and how to do that with the command line.

We have already seen a few differences between CVS and Git, here is a new, fundamental one.

First, you work in your working directory. It works fine. Then it's time to commit.

With CVS, first you have to get the changes from other people on the server with the `cvs update` command. Most of times, there is no conflict. Your local changes and the ones from the server are cleanly merged, sometimes with backup files. But if the same files on the server have heavily been modified, the merge may have produced a lot of
conflicts, making your local files unusable. Then you will have to deal with backups to get again something working. In the real world, I never had such trouble with CVS since I started using it. So this was not so bad.

With Git, the philosophy is radically different. *First*, you must commit your work locally. This is because Git needs to know your changes before it can help you. When your work is safely in the local Git database, you can safely merge, go backwards, etc.

With CVS, the rule was: commit only clean things. This was because the commit operation put your changes directly to the official sources. But with Git, your commits are stored locally. You can make several commits and rework them as you wish. Then, when you are satisfied with your local commits, you can *push* them to the official repository. Github takes this even further, you're allowed to push anything you like and when satisfied with state of things, *then* do a pull request. More details [[here|Github basics and guidelines]].

Concretely:

- You work hard on your working directory. You can periodically use `Git Gui` or another `diff` tool to see your changes. Then it is time to commit.
- Commit your work locally. There are several ways to do that.
  1. Use Git Gui. This is my preferred method, because you see what you are doing.
  1. Use the command line. In any case, if you have created new files, you must add them to Git using `git add my_new_file`.

Then the simplest solution is to commit all the changes from your working directory with `git commit -a`. If you have verified your working directory just before with `git diff`, that's fine.

The second solution is to move your changes to the index before committing. It is more complex, but this method allows you to commit only part of your changes.

To add a all the changes of a single file to the index, do `git add the_file`. You can even add all the changes of the working directory recursively to the index by using `git add .`.

A more subtle method is to imply type `git add -p`. This way, Git will show you every change of your working directory and will ask you if you want to put it in the index or not.

After that, you can check the contents of the index with `git diff --cached`.

Then you can commit the index with `git commit`. The commit will always success, and your work will be safe.

- Get the work of other people from github. The best way is to use `git pull --rebase`. This way, if someone else
has made some work on on github, your commits will be moved on top of other people's changes. Most of times, there will be no conflicts. If there are conflicts, well, that will be a different story. The advantage of using the `--rebase` option is to make the history linear, in the case of there has been concurrent modifications. Then the
history will be more easily readable.

- Check that the history looks like what you expect: `git log --oneline --decorate --graph --summary`. You can always check the changes of your commit with `git show your_commit_id`.

If there is something wrong, it is possible to rework the history. But that's a different story. Most of times, everything is OK.

- Upload your work to SourceForge:
`git push`
But beware, after your work has been pushed to the official github repository, you can't go back. Of course, you can still make further corrections, commit and push them, but they will be visible in the history.

That's all!

This might look a bit complicated, but with a bit of practice, it is really simple. Also, using `Git Gui` or any other graphical tool makes the commit process much more comfortable.