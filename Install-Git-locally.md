Now that the EmuTOS sources are stored in Git, developers will need to install Git and use it for commits. Here is a quick summary.

### Install Git

On Debian/Ununtu systems, use:

`sudo apt-get install git gitk git-gui`

On plain Windows, install Git for Windows (a.k.a. MSysGit)

https://msysgit.github.io/

On Windows/Cygwin, install the following packages:

`git` `gitk` `git-gui`

Note that the Cygwin graphical tools requires an X11 server. Personally, I use the git command line from Cygwin, and the graphical tools from MSysGit. The best of the 2 worlds.

### Configure Git globally

Those settings will be stored in the `$HOME/.gitconfig` file, you need to run the following commands only once.

Beware, if you use both Cygwin and MSysGit on Windows, each one uses its own environment: you will have to do the global configuration twice.

Tell Git to colorize diffs, etc.

`git config --global color.ui auto`

Select your favorite text editor for typing changelogs (vim, gedit...)

`git config --global core.editor vim`

Use the new behavior for when pushing branches

`git config --global push.default simple`

Define your name and email which will be used for commits

`git config --global user.name "My Display Name"`

`git config --global user.email "mylogin@myemail.com"`

Then if your favorite text editor is vim, if the colorization is not yet enabled, turn it on with:

`vi ~/.vimrc`

Add a line with:

`syntax on`

### Generate an SSH key pair on your computer

Developers access the github remote repository through SSH. By default, the password is asked every time you access the server, that's very annoying. To securely connect to github without having to enter the password, you have to use an SSH key instead. It might look complicated, but it is not. Basically, you generate a private/public key pair on your computer. Then you upload your public key to your github account. And you're done.

The easiest way to manage keys is with `Git Gui`. To run it from the command line, type `git gui`. In the menu, click `Help > Show SSH key`. If you don't have a key already, click on `Generate Key`.

You might be asked for a passphrase to protect your key locally. You can leave it empty.

The key is a big long line of random characters beginning with ssh-rsa or ssh-dss. Copy it to the clipboard using the `Copy to clipboard` button.

Alternatively, you can use the command line.

See your current public keys

`cat $HOME/.ssh/id_*.pub`

Generate a new key pair

`ssh-keygen -t rsa -b 2048 -C "a clever comment identifying user/computer"`

Then you can export it using the above command

### Upload your public key to github

**TODO**

*Beware* there is a small delay. You may have to wait between 1 and 10 minutes before the key becomes effective. Don't get crazy if SSH still asks for password! After that delay, your local Git and SSH tools can access github without password.

### Download the github sources
`git clone git@github.com:freemint/freemint.git freemint`

The last parameter is the name of the directory which will be created locally

On Windows *only*, if you use mix Cygwin and MSysGit like me, ignore file permissions to avoid trouble

`git config core.fileMode false`

### Use your Git tools on FreeMiNT sources!
`cd freemint`

Command-line tool.
Example to see the history:

`git log`

Press q to exit, like less

See the commit history graphically. Lightspeed!

`gitk`

Git Gui to see your local changes and commit them

`git gui`