
## 1. Goal
The purpose of this wiki page is to explain how to make a _redlines_ version of a paper if the paper is written in Overleaf (so tex) rather than in Lyx (where we can do a compare-merge within Lyx itself). This involves making a version of the paper that cumulates the differences between the current version and a previous version (usually one submitted to Chase or a journal) and explicitly shows the changes made in the current from the previous versions. If there is a line that gets deleted, it is struck through, and if one gets added, it is highlighted in someway. For example:
> "~~This is a line from the previous version.~~ But this is its replacement in the new version."

While there are multiple ways to do this, this guide will capture the one of the easier methods we have found to work.
 
## 2. Set up

We will be using a Perl script called `latexdiff`, which will run on your respective local. Since it is a Perl script, you would need Perl to be installed in your local computer. For MacOS, Perl will come with your computer and no further step is required. For windows, you might need to install Perl [here](https://www.perl.org/get.html).

#### Downloading `latexdiff`

This downloading guide is adapted from [here](https://www.overleaf.com/learn/latex/Articles/Using_Latexdiff_For_Marking_Changes_To_Tex_Documents).

_For Windows_: 
* Download `latexdiff` from [here](https://www.ctan.org/tex-archive/support/latexdiff)
* Unzip the `latexdiff` files and copy them to the `Perl > bin` folder (default installation in C: drive)
You should be good to go!

_For MacOS_:
Downloading Tex Live Utility should suffice to run `latexdiff`. For more information about Tex Live Utility, see [here](https://amaxwell.github.io/tlutility/). 

## 3. Using `latexdiff`

Once you have set up `latexdiff`, the process is straightforward. To do the diff, you need to have a `.tex` file of the older version of the paper and a `.tex` file of the new version of the paper. Once you have these, go to your command line/terminal and perform this line of code:

```
latexdiff old_paper.tex new_paper.tex > diff_paper.tex
```

And this should give a very nice `.tex` file with all the differences highlighted. The default is the deleted text is in red and struck-through, while the added text is in blue. You can change up these defaults in the command line and the different options can be seen either by writing `latexdiff -h` in the command line, or in the documentation provided by the author [here](https://mirror.las.iastate.edu/tex-archive/support/latexdiff/doc/latexdiff-man.pdf). 