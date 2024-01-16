## Works well
### Debugging
*  GPT is quite helpful when debugging code. Simply copy and paste the code into the textbox and write after it: "debug this."
### GGplot 
* GPT is best at drafting plots and telling you how to do specific things you otherwise would not know how to. 
* You can prompt the first by a) describing the data b) describing the plot. It is important here to take the extra time to be precise
* You can prompt the ladder by for example asking "how do I place and arrow inside of a ggplot bar plot." 
* Alterantivly, you can paste code in and write "add an arrow to this plot"
### Optimizing code for speed (only ok) 
* GPT is only ok at this
* Paste code and prompt gpt to "make this run faster" 
* GPT has a comprehansive understanding of `DataTable` which already increases speed a lot for slow code
### Issues with Git
* Prompt: "how do I do xxx in git" or "what does xxx mean in git"
### LaTeX tables 
* If you draw a table on paper, GPT will turn it into a passable latex table
* GPT is bad at the final polishing step 

## Works poorly
### Explaining econometrics 
* GPT can explain a basic difference in difference model, but will struggle with anything more complex, often making mistakes. 
### Coding in SQL Athena, Pyspark 
* GPT returns code that does not work 
### General technology issues inside Chase VDI
* The environment is proprietary and so GPT is unable to answer even pretty basic questions about where things are and how things work
###  Converting one coding language to another 
* Often GPT will say the file is too long or that it needs more information because the code types do not easily map