This is a guide for producing final paper materials for submission to AEA journals. The guide was produced by Xian with some minor edits from Pete. **PG 2024-04-02: This guide needs some small updates. It was written when we worked in Lyx; we now work in Overleaf.**

## References
[AEA Style Guide for Accepted Papers](https://www.aeaweb.org/journals/aer/submissions/accepted-articles/styleguide)

[AEA LaTeX/native file templates](https://www.aeaweb.org/journals/policies/templates)

## Instructions
_For all of the following, defer to the AEA style guide if there are inconsistencies or missing information. The goal is to match the AEA submission requirements_

1. Create a new folder that will contain the native files for submission. Also create subdirectories for figures and tables. E.g, create /submit/, /submit/figs, /submit/tables
1. Copy the AEA template files into the directory. This includes the aea.bst style for bibliographes, the AEA.cls file for the class, and the .tex file.
1. Export the lyx file which contains the paper to LaTeX. File -> Export -> LaTeX (pdflatex)
1. Using a text editor or LaTeX editing environment (e..g TeXStudio, TeXShop), copy the contents of the exported file (excluding material not for publication such as online appendices) into the AEA template .tex file.
   1. Make necessary changes to the front matter for author names, acknowledgements, etc.  Include a short title for the running header.
   1. There might be a lot of unnecessary LaTeX commands in the file exported from lyx. E.g, a lot of \begin{onehalfspace} \end{onehalfspace} and colour settings. You can use a text editor (e.g. Sublime Text) to find and remove all of these first, to make copying into the template easier
1. Copy the figures and the tables into the template, using the figure and table environment examples in the template. Check that the files are “native files” which means that they should have extensions like “.tex” or “.pdf” rather than “.png”. You should be able to highlight text that appears in a native file (whereas you cannot in an image file).
   1. Remember to copy the correct captions and references
   1. Copy the necessary figures and tables into the appropriate subdirectory, and update the references in the LaTeX accordingly
1. Copy the .bib file to the /submit/ directory where the latex file is. Use the \bibliographystyle{aea} and \bibliography{bib_file_name.bib} commands after the main text to generate the bibliography
   1. If the lyx file includes separate bibliographies for the main text and the appendices, the exported lyx file might use the bibunits package and its commands instead. Since submission for publication only requires one bibliography, you should delete these, and use the natbib commands mentioned above.
1. The AEA only wants main text tables and figures, not the appendix. You might have trouble getting references to sections, figures, or tables in the appendix to show up. In order to get the references to work properly without actually having an appendix, compile the full document latex (exported from lyx, with appendices) to generate an .aux file, and follow the instructions at [this](https://tex.stackexchange.com/questions/269157/hide-appendix-while-being-able-to-refer-contents) stackexchange question. 
1. One thing to be careful about with indexing is that the AEA indexing style is for the introduction to be unnumbered whereas the lyx default is to include it as a numbered section. You need to remove this number. The lyx default is also for the section indices to be roman style rather than in arabic which is the lyx default. For references in the lyx generated appendix to be correct you will need to change these settings in Lyx (by adding 
`\renewcommand\thesection{\Roman{section}}
\renewcommand\thesubsection{\Roman{section}.\Alph{subsection}}`
to the Lyx document preamble

