To see these tools in action we can use a UK House of Commons Debate on legislation to relax the abortion laws from the early 1960s. This was analysed by Bara et al. 2007 who also kindly provided the dictionary we'll use here.  The 'documents' we'll look at are the contributions of the 22 Members of Parliament that spoke in the debate, scraped from the online parliamentary record and concatenated so that we have a file for each speaker.  The documents in a folder called `uk-debate-by-speaker` and the dictionary `bara-et-al.ykd` can be found [here]().  We'll start by doing a dictionary-based content analysis with `ykcats`

## How to use `ykcats`

To start we'll follow the original paper and apply the dictionary to the documents.  Open a terminal and `cd` to where the documents and data have been unpacked.  Then type

    ykcats -dictionary bara-et-al.ykd uk-debate-by-speaker 

This will apply the content analysis dictionary to the contents of the folder and push the results to the screen

    ,incoming.txt,advocacy,legal,medical,moral,procedural,social,WordCount
    abs-Mr William Deedes.txt,201,36,11,28,14,87,25,1478
    abs-Sir John Hobson.txt,348,36,22,65,9,144,72,2808
    no-Mr Kevin McNamara.txt,406,68,38,96,8,125,71,3009
    ...

If you're not sure what to do with this, you should read the page on interpreting the output of a content analysis.

### Output formats

The output we just generated is in csv format which is not so useful on the screen, so we specify an output file `bara.csv`

    ykcats -dictionary bara-et-al.ykd -output bara.csv uk-debate-by-speaker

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

    usage: ykcats [-encoding <encoding>] [-locale <locale>] [-oldmatching]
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

  