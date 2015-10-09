# Quick introduction 
 
There are five programs available from the `jca` script  (Replace `jca` with
`java -jar jca-0.2.4.jar` if you are running on Windows or don't want to set up the shell).
 
Here are the applications.  To get quick usage information type 
 `help` where the options and files arguments would be.

Note: If you specify folders in the files argument the files within that folder will be used, but not any files that may be inside sub-folders.

## Category counter

    jca cat -dictionary <dictionaryfile> [options] [files]

Apply a content analysis dictionary to a bunch of files and record the
result in a CSV file.  For `<dictionaryfile>` you can use Yoshikoder dictionaries, VBPro formatted files, LIWC dictionaries, and some others. 

## Word counter

    jca word [options] [files]

Count words and drop the results in LDAC or Matrix Market format into a folder.

## Concordancer

    jca conc [options] [files]
  
Construct concordances, i.e. lines of 'keywords in context', for a word or phrase, or from a category in a content analysis dictionary.

## One liner
    
    jca line [files]

Turn folders of documents into Mallet's prefered one-per-line format.  This has three columns.  The first two are the file's old name and the final one is the text in one long line.

## One liner
    
    jca desc [files]

Report some simple document statistics on the files.
