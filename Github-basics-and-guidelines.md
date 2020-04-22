Be sure to read [[Git introduction by Vincent Rivière]] first, as this is a follow up to his nice tutorial. It goes without saying that you should take a look at the [official (and very easy going) documentation](https://help.github.com/), too.

### The fundamental difference against SourceForge repositories

The most notable difference, which may be even attributed to github as an "inventor" of this approach, is so called forking based development.

Normally, you'd just have a server repository which you regularly `pull` to your local `master` branch and `merge` / `rebase` / `branch` into your local development branches. Then you work on a feature or bug, make `git diff` against master and send patch to the mailing list, to the author etc.

When you think about it, it's quite limiting. Usually you're not allowed to `push` your branches to the server (even if it's harmless, `master` branch is not affected) so if your disk dies, you're doomed (a less catastrophic scenario is that you like to work from several places). And this "you're not invited on our server" attitude resembles the CVS/SVN times so much, doesn't it?

So what github did is to allow everyone to have its own *server* repository, instead of one central.

### Typical development cycle

1. Go to https://github.com/freemint/freemint
1. Press **Fork** button
1. Go to the forked repository (yours) (https://github.com/mikrosk/freemint in my case)
1. Click **Clone or download**
1. `git clone git@github.com:mikrosk/freemint.git` or `git clone https://github.com/mikrosk/freemint.git`
1. Do whatever you want -- rewrite your commits, history, create and delete branches, ...
1. When done, github will notice that there are some changes against **upstream** `master` (upstream = the original owner of the repository/code) and offer you a button with **Pull request**
1. There you can review your changes, describe your change, solve conflicts and press **Create pull request**
1. The (upstream) repository owner will look at the changes, comment lines of code which he thinks should be changed or include your change into the official repository

So you see, it's much more relaxed, you're even allowed to rewrite history in your repository because, well, nobody cares. The result is always a `diff` against last common git commit.

### How to stay in touch with upstream

This is another common scenario -- at one point in time you've forked the repo, you work on feature for some time and have been wondering whether your code is still compilable against upstream `master`, right?

[Github documentation](https://help.github.com/articles/syncing-a-fork/) provides a nice tutorial, so just in a few words:

1. You will have two `origin`s, one for your server repository and one for the upstream server repository (literally you will have two `master` branches available)
1. You (obviously) work and push stuff to **your** `master` branch
1. But nobody stops you `fetch`-ing **upstream** `master` from time to time -- then you can easily `merge` or `rebase` `upstream/master` to your development branch. Or, much cleaner: switch to your local `master` branch, `merge` or `rebase` `upstream/master` there and then `merge` or `rebase` local `master` to your development branch. Sounds scary but once you've done it a couple of times, it's a piece of cake, really (esp. with SmartGit).

### Random hints and best practices (anyone feel free to expand this list!)

* feel free to delete any useless branches in your fork -- for instance, `freemint` contains many archaic tags and branches which only clutter git history, esp. in UI tools. You're free to keep `master` branch only.
* I (@mikrosk) personally like using [SmartGit](http://www.syntevo.com/smartgit) for many tasks, esp. merging and viewing logs is much more comfortable than command line. Free for non-commercial usage.
* `freemint`, `mintlib` and some others use [Travis CI](https://travis-ci.org) auto build system. That means you can be always sure that the code base is compilable and if it isn't on your machine, it's most likely a setup issue. However, when you **fork** the repository, you perhaps wants to see build status of **your** repository on Github, instead of the **upstream** one. To do this you have to setup a travis-ci account, sync it with **your** repository and replace the badge url in `README.md` for yours.