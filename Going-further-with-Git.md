I have already described the basic commands and concepts of Git. This should be enough for daily work, or at least for further discussion.

Now I'm going to give you a few hints about advanced features, and good pointers to further documentation.

1. As I told you, a nice feature of Git is the ability to rework commits before push. The easiest way is to add `--amend` on the commit command line. This way, Git will not add a new commit, it will just append your new changes to the previous one. `Git Gui` also has such feature: just on top of the commit message, there are radio buttons to make a new commit or fix the previous one. Beware, `commit --amend` changes the history, so don't use it if you already have pushed your work.

1. One of the biggest skills of Git is to efficiently work with branches. The main branch is called `master`, when doing daily work it is OK to work directly on master and commit changes. When doing longer parallel tasks, it may be better to create a dedicated development branch for local commits, which will not be pushed. For example, I
currently have a few branches for my unpushed long term work. A "flexcan" branch for my current developments on Eiffel/CAN support on ColdFire Evaluation  Boards. A "coldfire" branch with my various unpushed work relative to ColdFire, etc. Previously, with CVS, those branches were just separated working directories with uncommitted 
changes. Now they are clean Git branches, and my work is committed locally. So all my EmuTOS work is safely archived in a single local Git repository, I no longer have uncommitted changes.

1. Git is expert at merging branches. The keyword is `merge`. When branches have diverged for parallel developments, Git can easily merge them to reintegrate the work to the master branch. Actually, your local
branch is called `master`, while the remote github repository is considered as another branch called `origin/master`. When you push your work, you actually merge with the remote repository.

1. The Git database is actually an oriented graph of `commit` objects. Each object points to 1 or more parents. You can see the that graph when using `git log --oneline --graph --all`. Git can easily move the working directory to any node of the graph, keywords are `checkout` and `reset`.

1. Git can completely rework the history: `squash` several commits into one, split a single commit into several ones, move commits across branches, etc. The keyword is `rebase`. This way, we can keep the history clean. Internally, it is exactly as if Git creates patches between versions and applies them elsewhere.

1. Git can work with multiple `remote` repositories. Usually, we have a single remote which is locate on the development server (e.g. SourceForge). But Git can easily pull objects from multiple repositories, know several remotes, etc. This feature is the basic idea behind [[Github's way of handling remote directories|Github-basics-and-guidelines#the-fundamental-difference-against-sourceforge-repositories]] where we actually have our own repository and create pull requests against the official one.

1. The local repository is stored in the `.git` directory at the root of the current working directory. It is remarkable to note how efficiently it is compressed. All the 13 years history of EmuTOS is stored in less
than 6 MB after aggressive repack, with all versions of all files. And extracting anything is lightspeed.

Now a few pointers to more exhaustive documentation:

The Git Reference Manual:
http://git-scm.com/documentation

The Git Cheat Sheet:
http://ndpsoftware.com/git-cheatsheet.html

The Pro Git book:
http://git-scm.com/book

And many, many blogs with real-world usages.