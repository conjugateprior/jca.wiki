These are instructions for [Release v0.2.4](https://github.com/conjugateprior/jca/releases/tag/v0.2.4).

Installation comes in two parts.  

 * Install the most recent Java, or update to it if you don't already have it.  You can do that by pressing the big red button at <http://java.com> and following the instructions.

 * If you're on OSX or Linux, unpack the `.tar.gz` file in your local bin directory and ensure the file `jca` is executable.  If that didn't make sense, there's a longer description below for you.
 
   If you're on Windows, unpack the `.zip` file and extract the `jac-0.2.4.jar` file to
   somewhere you can find it again.

### Slow version

In the following, I'll assume that when you click on it your browser saves the zip file in a folder in your home directory called `Downloads` because you're running OSX. I'll also assume that your username is `nicole`.  Because, why not?

Now open a terminal window (by double clicking on the Terminal application in the `Utilities` folder of your `Applications` - it has an icon like a black rectangle).  Welcome to the command line.  Type 

    ls

You should see a list of folders in your home directory: Documents, Desktop, and suchlike.  If you also have one called `bin`, then we're done with this step.  If you don't see one called `bin` then type

    mkdir ~/bin

to make one.  The tilde sign is short for 'my home directory, wherever that is and whoever I am'.  That is, for user `nicole` on a Mac it is short for `/Users/nicole`, so we have just made a directory called `/Users/nicole/bin`.  It will show up as a regular folder in the Finder.  Next we move things into that folder. 

Now we go there

    cd ~/bin

notice that the prompt changes to reflect where we are.

If the downloading went right, you should now have the release file on your disk.  It is possible that it has already been partially or completely unpacked on the way in.  In which case, next to it might be another file next to it called `jca-0.2.4.tar` or even another folder called `jca-0.2.4` already unpacked.  I shall assume your downloads land in your `Downloads` folder.  

To see what you've got to work with, type

    ls ~/Downloads/jca*

If you see something called `jca-0.2.4/` (an unpacked folder) then type

    cp ~/Downloads/jca-0.2.4/* .

to copy the contents to the `bin` directory you're currently in (called `.`, which is shorthand for 'wherever I am in the filesystem right now').

If you see something called `jca-0.2.4.tar` then type

    tar xvf ~/Downloads/jca-0.2.4.tar .

to unpack contents of the archive into `bin`.

If you only something called `jca-0.2.4.tar.gz` then type

    tar zxvf ~/Downloads/jca-0.2.4.tar.gz . 

Now to set the file permissions.  If you type 

    ls -F

again you should see `jca*`.  That's the executable you'll use.  If there is no `*` after the name then it's not executable and we need to make it so.  To do that type

    chmod 755 jca

To make this file callable from anywhere in the file system, the `bin` directory needs to be on your path.  To see what's currently on your path type

    printenv PATH

If you see `Users/nicole/bin` there, in the colon separated list of paths, then we're good.  If you don't then we need to put it there.  So type

    emacs ~/.bash_profile

If this file does not already exist, the emacs window will look empty, but that's fine.  Whether it existed before or not, paste this line in anywhere you find convenient.

    export PATH="$HOME/bin:${PATH}"

Now save the file by typing ctrl-s (i.e. hold down control and press the 's' key) and then close the editor (ctrl-x then ctrl-c).

To test whether all this setting up has worked, open up a *new* terminal window (the Apple-key and 'n' will do that) and type 

    jca cat help

All being well you should get output looking like:

    Missing required options: output, dictionary
    usage: cat [-encoding <encoding>] [-locale <locale>] [-oldmatching]
           [-output <folder>] [-format <format>] [-silent] -dictionary
           <file> [doc1.txt doc2.txt folder1]
    -dictionary <file>     Content analysis dictionary in Yoshikoder
                           ('.ykd'), Lexicoder ('.lcd'), Wordstat ('.CAT'),
                           LIWC ('.dic'), or VBPro ('.vbpro') format
    -encoding <encoding>   Input file character encoding (default: UTF-8)
    -format <format>       One of: utf8, text (default: text, which here
                           means UTF-8)
    -help                     Show this message, then exit
    -locale <locale>       Locale for input files (default: en_US)
    -oldmatching           Use old-style pattern matching
    -output <foldername>   Name of output file (default: stdout)
    -silent                Switch off progress dots. Without flag, dots are
                           shown)

And you're done.
