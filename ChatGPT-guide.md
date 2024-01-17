## Works well
### Debugging
*  GPT is quite helpful when debugging code. Simply copy and paste the code into the textbox and write after it: "debug this."
*  GPT is also good at interpreting errors. This may be especially useful for coding inside Chase, since we can't (yet) copy out large chunks of code into GPT, but we can hand type error messages. This has been helpful for pyspark errors in builds. [Here](https://chat.openai.com/c/26bac9fc-c52d-43e3-9bd3-1237cadadfd3) is one example.
### GGplot 
* GPT is best at drafting plots and telling you how to do specific things you otherwise would not know how to. 
* You can prompt the first by a) describing the data b) describing the plot. It is important here to take the extra time to be precise
   * Sidenote: I (JL) have found that it works well to ask questions as if you were asking another human being on e.g. StackOverflow
* You can prompt the ladder by for example asking "how do I place and arrow inside of a ggplot bar plot." 
* Alterantivly, you can paste code in and write "add an arrow to this plot"
### Optimizing code for speed (only ok) 
* GPT is only ok at this
* Paste code and prompt gpt to "make this run faster" 
   * Fun fact from JL: A friend once did this with some code that was running too slowly in a programming competition and ChatGPT correctly identified and improved the slow part, after which the code was accepted
* GPT has a comprehansive understanding of `DataTable` which already increases speed a lot for slow code
### Issues with Git
* Prompt: "how do I do xxx in git" or "what does xxx mean in git" or "how do I fix xxx error in git?" 
  * Example [here](https://chat.openai.com/c/f9a8fad6-2419-4c27-bf9e-0bb489450e13) for error
### LaTeX tables 
* If you draw a table on paper, GPT will turn it into a passable latex table
* GPT is bad at the final polishing step 
### Brainstorming
* ChatGPT is much better than I would have expected at proposing explanations for economic phenomena.  [Example here](https://chat.openai.com/c/75be9ebe-25bb-42ae-bda1-49888f283007)
### Answering basic questions
* I initially would have expected that I'd continue to use Google for quick questions but that I'd use ChatGPT for longer, more involved questions Google is ill-suited to parsing.
* In fact, the reverse has been true for me: ChatGPT is very good at answering basic questions about programming or the world (e.g. I've asked lots of simple questions about basic `data.table` questions and have gotten answers much faster than I would have on Google), while for more complicated questions I've generally had more success searching on Google and looking for StackOverflow results.
* [Example here](https://chat.openai.com/c/29a4778d-b77e-4c5a-a0b1-79884d348a57): this was a much more useful/organized response than Google gave
* Example: like how to translate log changes into percent changes ([here](https://chat.openai.com/c/862b1b3f-d94a-4754-a77f-50b07dd04882)). This is something you can figure out buried in various pages when googling, but the Chat GPT answer is very clear and gives the "cookbook" directions.
* It does a reasonable job at some economics questions that might be relevant for a referee report or understanding something we are doing. For example [here](https://chat.openai.com/c/5e50d57d-eec9-4b98-99e7-9748b8734055) is a prompt about understanding the difference between a notch and a kink in bunching estimators. Be careful here because it might hallucinate, but in this case it does a very nice job.

## Works poorly
### Explaining econometrics 
* GPT can explain a basic difference in difference model, but will struggle with anything more complex, often making mistakes. 
### Coding in SQL Athena, Pyspark 
* GPT returns code that does not work 
  * PN addendum: I have found that it is quite helpful in explaining and remediating errors from Pyspark code though.
### General technology issues inside Chase VDI
* The environment is proprietary and so GPT is unable to answer even pretty basic questions about where things are and how things work
###  Converting one coding language to another 
* Often GPT will say the file is too long or that it needs more information because the code types do not easily map
### Involved coding questions
* ChatGPT is extremely helpful when I want to remember how to do something that can be done in a line or two of pretty simple logic.  I've found that it struggles to understand and answer longer questions involving larger segments of code, and it's very hit-or-miss whether it produces correct output.