# Installation instructions

These are instructions for [Release v0.2.1](https://github.com/conjugateprior/jca/releases/tag/v0.2.1).

Installation comes in two parts.  In the first part you install the most recent Java.  Do that by pressing the big red button at <http://java.com> and following the instructions.  

The next parts unzip the tools into your local `bin` directory, creating it if necessary, and set your path up.

If you're already a command line kind of person then you probably already have the second part arranged to your liking.  The following instructions are for those who are coming to this cold.

## OSX and Linux

### Get the tools

This is best done by downloading a release.  I'll assume that when you click on it your browser saves the zip file in a folder in your home directory called `Downloads`.  This is the default setting on Mac, so you may have to adjust a little to your local set up.  I'll also assume that your username is `nicole`.  Because, why not?  

You should now have a zip file called `yktools.zip` in a folder whose full path is `/Users/nicole/Downloads/yktools.zip` or `~/Downloads/yktools.zip` for short.  (The latter 'tilde' formulation works however you operating system chooses to identify your home directory.)

### Unpack the tools to your local bin directory

To do this, open a terminal window (called Terminal on your Mac and hidden in the Utilities folder of your Applications) and type

    mkdir ~/bin
    unzip unzip -j -d ~/bin/ ~/Downloads/yktools.zip 

You now have a `bin` folder containing the tools.  The next step is make sure they can be called from anywhere.

### Check the permissions are right

If you to type

    ls -lh ~/bin/

then you should see something like

    -rwxr-xr-x  1 nicole  staff    55B 17 Dec 11:19 ykcats
    -rwxr-xr-x  1 nicole  staff    59B 17 Dec 11:19 ykconc
    -rw-r--r--  1 nicole  staff   802K 17 Dec 11:19 ykconcordancer-0.2.0.jar
    -rw-r--r--  1 nicole  staff   802K 17 Dec 11:19 ykreporter-0.2.0.jar
    -rw-r--r--  1 nicole  staff   802K 17 Dec 11:19 ykwordcounter-0.2.0.jar
    -rwxr-xr-x  1 nicole  staff    58B 17 Dec 11:19 ykwords

The shorter filenames are the actual tools you'll call and they should have their executable bits set (the 'x's).  These correspond to 'user' (you), 'group', and 'global' (everybody).  Clearly the first one is the most important.

If you don't see the executable bits, you'll have to set them, by typing 

    cd ~/bin
    chmod 755 ykcats ykconc ykwords

### Set the path 

To be able to call these tools from wherever you're working they your new `bin` folder (`/Users/nicole/bin` but also known as `~/bin` ) needs to be on your shell PATH.  So we first check what your path is currently by typing

    printenv PATH

If `/Users/nicole/bin` is *not* in the list, then we should make sure it is there every time we open a terminal window.  So now type

    emacs ~/.bash_profile

If this file does not already exist, the emacs window will look empty, but that's fine.  whether it existed before or not, paste this line in anywhere convenient.

    export PATH="$HOME/bin:${PATH}"

Now save the file by typing ctrl-s (i.e. hold down control and press the 's' key) and then close the editor (ctrl-x then ctrl-c).

### Test it works  

Open up a *new* terminal window and type 

    ykconc

All being well you should get output looking like:

    Missing either dictionary and category arguments, or pattern argument
    usage: ykconc -pattern <pattern> | -dictionary <file> -category <category>
                  [-locale <locale>] [-encoding <encoding>] [-window <number>]
                  [-output <file>] [-format <format>] [file1 file2 | folder1]
     -category <arg>             Category from content analysis dictionary
     -dictionary <arg>           Content analysis dictionary
     -encoding <encoding>        Input file character encoding (default:
                                 UTF-8)
     -format <format>            One of: text (the default), utf8, html, latex
     -help                       Show this message, then exit
     -locale <locale>            Locale for input files (default: en_US)
     -output <category>          Name of output file (default: stdout)
     -pattern <pattern>          Word or phrase to match (wildcards allowed)
     -window <number of words>   Number of words either side (default: 5)

And you're done.

## Windows 

Actually I've no idea do command line things on Windows.  But I'm sure I'll find out.

