To see these tools in action we can use a UK House of Commons Debate on legislation to relax the abortion laws from the early 1960s. This was analysed by Bara et al. 2007 who also kindly provided the dictionary we'll use here.  The 'documents' we'll look at are the contributions of the 22 Members of Parliament that spoke in the debate, scraped from the online parliamentary record and concatenated so that we have a file for each speaker.  The documents in a folder called `uk-debate-by-speaker` [here](http://dl.conjugateprior.org/debate-by-speaker.zip) and the dictionary `bara-et-al.ykd` can be found [here](http://dl.conjugateprior.org/bara-et-al-dict.zip).  Download them and unzip them somewhere.

We'll start by doing a dictionary-based content analysis with `jca cat`

## How to use `cat`

To start we'll follow the original paper and apply the dictionary to the documents.  Open a terminal and `cd` to where the documents and data have been unpacked.  Then type

    jca cat -dictionary bara-et-al.ykd uk-debate-by-speaker 

This will apply the content analysis dictionary to the contents of the folder and push the results to the screen

    ,incoming.txt,advocacy,legal,medical,moral,procedural,social,WordCount
    abs-Mr William Deedes.txt,201,36,11,28,14,87,25,1478
    abs-Sir John Hobson.txt,348,36,22,65,9,144,72,2808
    no-Mr Kevin McNamara.txt,406,68,38,96,8,125,71,3009
    ...

If you're not sure what to do with this, you should read the page on interpreting the output of a content analysis.

### Output formats

The output we just generated is in csv format which is not so useful on the screen, so we specify an output file `bara.csv`

    jca cat -dictionary bara-et-al.ykd -output bara.csv uk-debate-by-speaker

We can examine this file either by opening it up in a spreadsheet or loading it into R.  If you're using your own materials you might find it useful know that the output is wherever possible encoded in UTF-8.  This may or may not be your system encoding (if you're running a Mac or a sane Linux it is).  If it isn't you might need to specify it.

To load it from inside R, use

    bara <- read.csv('bara.csv', header=TRUE, row.names=1)

### Dictionary formats

The `bara-et-al.ykd` dictionary is saved from the Yoshikoder content analysis software, but if you don't use that application you probably have your dictionary in a different format.  The `ykcats` tool accepts dictionary files in the following additional formats, recognizing each from the suffix of the file

  * VBPro (suffix `.vbpro`)
  * Wordstat (suffix `.CAT`)
  * Lexicoder (suffix `.lcd`)
  * LIWC (suffix: `.dic`)

The VBPro format is particularly convenient for throwing together a dictionary in a hurry.  Such dictionaries look like

    >>Advocacy<<
    object*
    override
    >>Advocacy<<
    relig*

where the category names are anything between `>>` and `<<` and the words underneath are word patterns to match, one per line.  You can write one of these in any text editor and hand it to `ykcats` as a dictionary (for extra security, save it as UTF-8).  You can use wildcards e.g. `patt*` which will match 'pattern' and 'patterns', but the dictionary has no nested categories and you cannot match multiple word patterns like `honourable member`.  

Support for the Wordstat format is still rather experimental (I don't have a Wordstat intallation) but Lexicoder and LIWC dictionaries should work. 

### Files, encodings, and locales

You can set the locale and character encoding of the documents by adding extra parameters.  `ykcats -help` will summarise the options 

    usage: cat [-encoding <encoding>] [-locale <locale>] [-oldmatching]
               [-output <folder>] -dictionary <file> [doc1.txt doc2.txt
                folder1]
     -dictionary <file>     Content analysis dictionary in Yoshikoder
                            ('.ykd'), Lexicoder ('.lcd'), Wordstat ('.CAT'),
                            LIWC ('.dic'), or VBPro ('.vbpro') format
     -encoding <encoding>   Input file character encoding (default: UTF-8)
     -help                  Show this message, then exit
     -locale <locale>       Locale for input files (default: en_US)
     -oldmatching           Use old-style pattern matching
     -output <folder>       Name for an output folder

The locale is specified in the usual underscore notation as US english, and we now know that the default is 'UTF-8'.  Change those if your documents aren't in english and UTF-8 encoded.  

The most important of these is the character encoding - get that wrong and the output will look like nonsense characters.  

The choice of language is not very important and the country even less so.  In theory these control what we think a word is, but in practice it's either rather obvious (European languages use whitespace to separate words), or too hard to figure out quickly (Chinese, Japanese, Thai...)  If you have documents in a language that does not use whitespace to separate words e.g. Chinese, then you might want to run them through a segmenter first.

A quick note on the files:  We gave the name of a folder full of files.  We could also have named the files individually or added folders from one place and filenames from another.  Either way, the tools will only search for documents one level down.  That is, all the documents have to be directly inside `uk-debate-by-speaker` not inside any of its subfolders.

## How to use `conc`

`conc` generates concordances, also known as 'keyword in context's.  For example, to see all the words in the `moral` category of our dictionary as they occur, type:

    jca conc -dictionary bara-et-al.ykd -category moral uk-debate-by-speaker 

The output generated starts 

    ---- abs-Mr William Deedes.txt
    cannot speak authoritatively for the [Church], is really to steer clear
        confronted with a choice between [humanity] and illegality, and they work
                of men, diverse in their [religious] outlook and the application of
    ...

where each token that matches a pattern in the `moral` category is listed with 5 words either side.  This is useful if you want to check whether a pattern really does match words appearing in contexts consistent with the intended meaning of the category. 

The title of the document is marked with a dashed line and the matches are in the order they appear in each document.

### Changing window and format

The window can be changed to, e.g. 10 words either side of the match by adding the argument `-window 10`.  

If you'd prefer to ponder the concordance in a web browser specify an output file and html as the format  

    jca conc -dictionary bara-et-al.ykd -category moral -output moral.html -format html uk-debate-by-speaker

You can view the result on a Mac by typing `open moral.html`, which will launch a browser with the concordance in it.  

Alternatively Latex users might prefer the output in a tabular environment that can be pasted into a document.  To get that, specify the format as `latex`. 


### Working without a dictionary

It's not actually necessary to use a category from a dictionary.  If you are simply interested in how your documents use a particular word or phrase you can search for a single pattern, e.g. 

    jca conc -pattern "catholic church" uk-debate-by-speaker 

There seems to be only one speaker who uses this phrase

    ---- yes-Mr David Steel.txt
     the attitude of the Roman [Catholic Church]. I entirely respect the doctrine
        in the attitude of the [Catholic Church] to the whole question of
    that public opinion in the [Catholic Church] is not necessarily behind the
    ...
