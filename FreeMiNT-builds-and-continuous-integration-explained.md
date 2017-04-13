Having automatic builds (meaning a complete build after each commit which can be tested and given feedback to by anyone) is great step towards improving quality of any free or proprietary product.

Another help for developers/maintainers is the ability to test other people's contributions: is their code free of conflicts (i.e. easily mergeable into the main code base) ? How easy is to see their code in a real life scenario (i.e. how easy to test is the final result) ?

Github teamed up with Travis (there are other options, too but this is far the most popular one) offers free solution to those issues and much more.

As explained in [Github introduction](https://github.com/freemint/freemint/wiki/Github-basics-and-guidelines), Github is tightly connected to the idea of so called Pull Requests. This is another challenge for system integrators, to make PRs as easy to verify/test/integrate as commits from project's main developers. This text should explain some basic concepts how I (@mikrosk) did it.

## Conflict detection

This is a vital part of Github without any effort. Github checks every PR whether it's possible to cleanly integrate it into the `master` branch (by default). If not -> you see a red warning.

## Automatic builds

This has been part of most of the [FreeMiNT projects](https://github.com/freemint) since the beginning. The idea is simple: install a cross compiler, try to build the project in its default settings and report results. Failed -> tell the contributor to fix his code. Works equally well for PRs, there's very little setup needed.

## Binary snapshots

In other words, output of the automatic builds. We want this mainly for two reasons:
1. Test the build in real world -- does it boot? Did it fix the bug?
1. Provide the latest version to play with to the users

Usually you can see this done in so called daily/nightly builds, i.e. at some specific time a build bot tries to build everything and publish it. But this may be not enough, esp. if we need immediate feedback on a questionable PR/commit from others (who are not able/willing to make experimental builds on their own).

Travis helps a great deal with this but it's not without obstacles:
* where do we put the snapshots?
* how to upload them securely, i.e. without putting passwords in plain text into the scripts?
* how to update it? overwrite or provide history? if the latter, how to present old versions without confusion the user?

I'll explain the approach taken on two separate scenarios, for publishing regular/official builds and for PRs.

### Regular (official) snapshots

This is the easier path. Let's look at our issues:
* the hosting can be provided by [github pages of the FreeMiNT project](https://freemint.github.io), it's nothing more than another `git` repository.
* access to this repository can be granted using so called [deploy key](https://developer.github.com/guides/managing-deploy-keys/#deploy-keys) which is encrypted by another per-project key, available only to the project's maintainers; decrypting happens only within `travis` script, so the key cannot be obtained from elsewhere
* since it's a `git` repository, we get [history for free](https://github.com/freemint/freemint.github.io/commits/master/builds)

So what happens in the `travis` script after each commit to any of the [supported projects](https://freemint.github.io/#snapshots):
1. get the sources
1. install cross compiler
1. build the sources
1. decrypt the deploy key
1. push the build to the freemint website's repository
1. vocally complain if there's an error in any of the steps.

### Snapshots from PRs

PRs are in many aspects similar to regular branches (and therefore to regular commits), however there's on *huge* drawback: we can't use any encrypted environment variables, i.e. we can't simply decrypt the deploy key and push the build output to the same repository as regular builds. Having the deploy key in unencrypted form would allow anyone with funny ideas to alter the FreeMiNT Project's website, delete all its content and so on.

After an exhaustive research I've come up with the least harmful solution: made a special one-purpose repository called `travis-pr`, serving as a storage place for (temporary by nature) PR builds. This repository has its deploy key publicly available and it's downloaded (and used) by each of the travis scripts when PR is detected.

All the other benefits (like history of builds for each PR which are just another folders within `travis-pr`) are kept.

There's one more problem to solve: how to announce the PR build's URL in given PR? Of course we could introduce some kind of agreement that all PRs are available at \<some specific url\>/\<pull request number\> but who would remind new users/testers about it every time? Fortunately, there's a way to automate this: we can mention specific pull request in a commit message and this commit message can contain an clickable url!

So what do we do is that every time a build output is pushed into `travis-pr`, its commit message contains URL to itself + given pull request's ID to have it mentioned on PR's discussion page as another comment (usually one of the first ones, after the list of commits). Pure magic! (and weeks of trial and error ;-))

## Releases

Releases can be automated as well. There's an option to automatically upload files into [github pages](https://docs.travis-ci.com/user/deployment/pages) as well as tagged builds into [github releases](https://docs.travis-ci.com/user/deployment/releases). I've decided not to follow this path (and do the uploading via classic `git push` + manage releases manually) because it's not possible to use anonymous (and easy to replace) deploy keys, only tokens tight to a specific user.

This can be changed later.

## How the scripts work / how to use them in your project

When developing the scripts, I had the following goals in mind:
* as reusable as possible, i.e. minimum copy&pasting for projects with nearly identical setup (same base repository, similar build process, same output repository, ...)
* working flawlessly in all possible scenarios: after regular commits, in PRs, in forked repositories and in forked repositories' PRs with zero or minimal changes; this most important goal is of course avoid of uploading someone else's build outputs into the official FreeMiNT repository
* making the results automatically visible via FreeMiNT's website or directly in the given PR

Let's look at the deployment in greater detail:
1. **Regular commits**: we assume the IV and key as `.travis/deploy.sh`'s arguments are present and valid, i.e. we can access `freemint.github.io` repository with them
1. **Regular PRs**: we assume the IV and key as `.travis/deploy.sh`'s arguments are not present (empty), i.e. we use the public deploy key for `travis-pr` repository as described in previous chapter
1. **Commits to freshly forked repository**: here we must be careful -- we don't have the IV and key present but on the other hand we want to be sure not to push anything into the official `travis-pr` repository, so in this scenario *we don't publish/deploy anything*, see below for instructions how to make this work again on forked repositories
1. **PRs to freshly forked repository**: while this is not so common scenario, in theory it can happen -- again, we don't want to push anything into the official `travis-pr` repository, so in this scenario *we don't publish/deploy anything*, see below for instructions how to make this work again on forked repositories

### Making the deployment work in a forked repository

It's actually pretty easy but you need some boiler plate before you start. Say you want to test your own `mintlib` builds or even better, debug/improve existing build scripts. The steps needed for that are as follows:
* fork `mintlib`
* fork the supporting repositories: `travis-pr`, `travis-scripts` and `freemint.github.io`
* setup [deploy keys](https://developer.github.com/guides/managing-deploy-keys/#deploy-keys) for `freemint.github.io` and `travis-pr` and optionally [encrypt them](https://docs.travis-ci.com/user/encryption-keys/)
* store `travis-pr`'s deploy key into its root as `pr-deploy-key` and `freemint.github.io`'s deploy key as `mintlib/.deploy-key`
* edit `mintlib/.travis.yml`, change `USER=freemint` to `USER=<your github name>` and commit

That's it! This will make use of aforementioned helper repositories, i.e. output of your builds will magically appear  there.