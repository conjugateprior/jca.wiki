# How to use the tools

To see these tools in action we can use a UK House of Commons Debate on legislation to relax the abortion laws from the early 1960s. This was analysed by Bara et al. 2007 who also kindly provided the dictionary we'll use here.  The 'documents' we'll look at are the contributions of the 22 Members of Parliament that spoke in the debate, scraped from the online parliamentary record and concatenated so that we have a file for each speaker.  The documents in a folder called `uk-debate-by-speaker` and the dictionary `bara-et-al.ykd` can be found [here]().

To start we'll follow the original paper and simply apply the dictionary to the documents.  Open a terminal and `cd` to where the documents and data have been unpacked.  Then type

    ykcats -dictionary bara-et-al.ykd uk-debate-by-speaker 

This will apply the content analysis dictionary to the contents of the folder and push the results to the screen

    ,incoming.txt,advocacy,legal,medical,moral,procedural,social,WordCount
    abs-Mr William Deedes.txt,201,36,11,28,14,87,25,1478
    abs-Sir John Hobson.txt,348,36,22,65,9,144,72,2808
    no-Mr Kevin McNamara.txt,406,68,38,96,8,125,71,3009
    ...

### Interpretation

This output is interpreted as follows: 

In each line, the first column is the number of words that were matched by one or more pattern in any the six content categories of the dictionary.  The following columns list how many tokens were matched to each category.  Thus in the first document 36 + 11 + 28 + 14 + 87 + 25 = 201.  

The final column is the total number of words in the document.  From this information we can see that 36/201 = 0.18 of this speakers codable content was in the advocacy category, which he deployed at a rate of about 24 per 1000 words (36 / 1478 * 1000).

### Hierarchical dictionaries

This dictionary has a flat structure.  If it were hierarchical then the the row of category counts would typically *not* add up to 201.  

For example, assume that the `moral` category has within it two subcategories that distinguish religious and church-related language `church`, from general ethical considerations `ethical`. Further assume that and all `moral` patterns are in one or other of these two subcategories.  Then the output would contain extra columns corresponding to the subcategories

     incoming.txt, ... moral, moral>church, moral>ethical, ...
     201, ... 14, 6, 8, ...

This structure is convenient if we want to be able to merge or separate the subcategories of `moral` in later analysis, but it does mean that the row of category counts now adds up to 215, not 201.  On the other hand, we are guaranteed that 6 + 8 = 14.

But not even this will be true if there are patterns considered to be `moral` but neither `church` nor `ethical`, that is: patterns associated with `moral` but not with any of its subcategories.  If these patterns were matched to 2 words in the first document then the output would look instead like  

     incoming.txt, ... moral, moral>church, moral>ethical, ...
     201, ... 16, 6, 8, ...

The upshot is: be careful what parts of the output you pass on to other tools.

### Preparing for later analysis

If you are planning to analyse your data using statistical tools that assume a contingency table structure, then the duplicated counts from a hierarchical dictionary are probably not what you want.  In these cases, pick a level of analysis and then remove the columns counting the sub and super categories.

For example, if you want to look at the relative emphasis of speakers across the six top-level content analysis categories in this dictionary you should first delete the first column `incoming.txt` and the last column `WordCount` and any subcategories of `moral`.  

(And if for some reason you needed an extra column counting 'words that were not captured by any content analysis category' you would want to create it as an extra column by subtracting `incoming.txt` from `WordCount` before you got rid of them).

### Pattern matching 

`ykcats` now accepts dictionaries with patterns containing wildcards (basically the `*`) and patterns matching multiple words.  This brings some subtle issues with word counting.  

The first issue is when multiple patterns match the same word token.  For example, the bara dictionary has no wildcards and therefore lists as matches in the `advocacy` category `objection`, `objectionable`, and `objections`.  If we replaced the first two with `objection*` but left `objections` then we would double count every instance of `objections` in a document - once as an exact match to `objections` and then again as a match to `objection*`.  With some care this kind of overlap can be avoided, but it is not always knowable in advance of seeing a document whether there are words that would match one or more patterns.

The issue is avoided by the tools by counting 'token coverage' not 'token matches'.  If for the sake of the example, `objection*` and `objections` were the *only* two patterns in `advocacy` and they matched e.g. the 120th, 175th, and 210th word in some document, then we would record 3 tokens matched to `advocacy`, even though 6 word to pattern matches were actually made.

Counting coverage rather than matches also solves a similar problem generated by multiple word matches. If we counted matches using the patterns `united kingdom` and `united` then every instance of 'united' that preceded kingdom would be counted twice - once for matching the first half of `united kingdom` and once for matching `united`.  Adding wildcards make this even harder to avoid the examining patterns.  As before, if `united kingdom` matches the 25th and 26th word tokens in a document then `united` also matches the 25th, but only the number of tokens covered by patterns in the category are recorded - in this case 2.  
 
### Caveats about pattern matching

Counting token coverage rather than matches removes the risk of double counting within each category.  It also removes the risk of double counting within a hierarchy of nested categories (technically the identities of the matched word tokens are 'percolated' up the category hierarchy from the lowest level).  However, it does not prevent a double counting of a word by two categories at the same level.  

For example, if the `church` and `ethical` subcategories of `moral` contained patterns that matched the same words, then each instance of those words in a document would increment both subcategories.  This is not, in general, possible to prevent.  (Sometimes it is not even problematic, depending on the purpose to which the dictioanry is put).  Note, however, that the counts associated with their supercategory `moral` would be correct and would not contain overcounts. 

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

