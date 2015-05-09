You want to install the 'JDK' for the latest version of the Java language.  As of 9 May 2015 the latest version of Java is called `Java SE 8u45`.  There are three steps:

 1. Pressing the big square button with a stylyzed coffee cup and the words 'Java' and 'Download' on [this page](http://www.oracle.com/technetwork/java/javase/downloads/index.html).

 2. You're now on a page entitled 'Java SE Development Kit 8 Downloads'.  Press the radio button marked 'Accept License Agreement' and click on the link associated with your operating system.

 3. After you've installed you'll want to make this version of Java available to command line applications.  How you do this depends on your operating system.  

    1. OSX and Linux: Open a Terminal window and type: 

       ```       
       touch ~/.bash_profile
       open -e ~/.bash_profile
       ```
       
       That will open an editor containing one of your hidden system files.  It's fine if there's nothing there yet.  Somewhere in this file (at the bottom is just fine) add the following two lines:
       
       ```
       export JAVA_HOME=`/usr/libexec/java_home -v 1.8`
       export PATH=$JAVA_HOME/bin:$PATH
       ```
       
       then save the file and close the editor.  Now open a *new* Terminal window and type:
       
       ```
       java -version
       ```
       
       It should now tell you you have Java 1.8 installed. 
        
     2. Windows: Err...