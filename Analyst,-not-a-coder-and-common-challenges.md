# Analyst, not a coder
(aka how to be an effective researcher)

Your job in gnlab is to analyze and answer questions about the world. Writing code is one small piece of answering questions. This might be a change from expectations in places where you have been a research assistant in the past or coursework you might have done. This page provides advice on the non-code aspects of being a successful analyst. 

## Understanding the objective
* One of the hardest parts of being an RP is that it is often difficult to understand the bigger picture: Why am I doing this task? How does it fit into the broader project? It is essential that you know the answers to these questions before you start working on the task.
* We try to communicate context four ways
  * Objective at the top of github ticket
  * Live discussion at standup
  * Weekly meeting
  * Practice runthroughs
* If we haven't succeeded in explaining the objective, please ask! A pet peeve of Peter’s from when he was an RP was being assigned work and not understanding how it fit in to the broader picture.

## Titling exhibits

Add a title to every table and figure you make with what you think the key lesson is.*

Think back to the motivation. Does your current draft of the exhibit answer the motivation? Why or why not? If not, consider mentioning this in your github comment or memo. 

*The one exception is that if you know for certain that an exhibit is going in a slide deck or paper then omit the title. But this is true for < 10% of the exhibits that we make.

## Getting stuck

It is normal to get stuck. At the same time, we put a high premium on working autonomously. When you are unsure between two choices, you can
1. ask us and wait for feedback
1. make a choice your self and include a note in the github comment: 
    > I had a choice between (a) and (b) and it wasn't obvious what to do. I provisionally made choice (a) for the following reasons, but glad to revisit. 

When possible, we prefer path (2) because this allows you to surface parts of your work that you are uncertain about while still pushing forward with the analysis


## Level of polish
A constant tradeoff in writing code and prose is that having good style is time consuming. How much time to invest in style and polish?
* For github comments and memos: more time for longer work products, more time where the subject matter is complex. Always proofread memos and material written for appendices of papers.
* For code: writing sloppy code is called going into ["tech debt"](https://en.wikipedia.org/wiki/Technical_debt). Code that is merged to `main` must follow the [style](https://github.com/ganong-noel/lab_manual/wiki/Code-style-guide) guide (and therefore not be sloppy). Debt has pros and cons. Be thoughtful about whether to go into debt and communicate when you are going into debt. 

__Tips on Proofreading__

* Print a hard copy
* Block external noise. Pascal has special headphones for this.
* Go to a place where no one will bug you. Peter likes to go to the fourth floor of Harris.

## Going in depth on hard problems
At times, we will give you hard problems to work on. The more you work independently and propose creative solutions the better. "Going deep" is obviously useful because it improves the research, but it also has professional development benefits. First, you will learn more by independently solving a problem. Second, if you are applying to grad school, our letter of recommendation will be more effective because we will have better and more concrete examples to point to.


## Common Types of Tasks

There are a few recurring types of tasks you will encounter while working in lab. In most cases, tasks will incorporate many of these aspects throughout their lifecycle, but usually one will comprise the majority of the work for that task.

* Diagnostic or exploratory work
  * Many tasks will start out like this, particularly the more open-ended ones
  * It's alright to go into tech debt for diagnostic tasks, especially if only a small part of the diagnostic code will be used later on
* Cleaning up code and prepping for production
  * This is the polar opposite of exploratory work, and many tasks will turn to cleanup towards the end. This is where you repay your tech debt
  * Often involves making code easy to read, run efficiently, and apply to a larger/better sample (expecting that the output won’t change although sometimes it does)
  * Exhibits ready for production will go through several rounds of cosmetic edits
  * PR code reviews also fall within this category, and a peer/PI can often spot debt you might have missed on a first pass
* Cross walking results
  * As specifications, data and objectives change, sometimes the same or similar tasks will produce different results. Many long tickets go through this at one point or another. The situation is similar for replicating other papers' results/methodology from scratch
  * The goal for this type of work is to track down which decisions cause the discrepancy between the current and prior results
  * This often requires coordinating with other RAs, or reading past RAs code/output. This is another reason why it's important to comment your code and write clearly (see below)

## Written output 

### Your first comment

An effective ticket comment usually includes
1. Choices you made (see "getting stuck" above)
1. Statistical output (tables or figures) 
1. Written interpretation of the output
    * does this answer the assigned question?
    * does it make sense given what you know about the project more broadly?
    * does it make sense given what you know about the world? (compare to what you find via google)
1. Next steps (if ticket is not ready to close) 
    * if left to my own devices, this is what I would do next
    * here are some other options that I considered

For longer comments, it should be easy to quickly get the main takeaway with a [TLDR](https://www.howtogeek.com/435266/what-does-tldr-mean-and-how-do-you-use-it/).

The "details" part of a comment should be easy to skim. Use section headers, bolding and underlines. [This guide](https://github.com/ganong-noel/lab_manual/wiki/Memo-Writing-Guide) shows how to write skimmable comments. 

### Subsequent comments

We will invariably ask for additional iterations of output. This is challenging because it because it adds an additional variable: your answers might change. A good response includes the four items above, together with: 

5. Does the answer exactly replicate? 
    * Did the numbers change a little bit, but the interpretation is the same? (we call this "numbers changing")
    * Did the numbers change a lot? (we call this "sentences changing" or "substantively changing")
    * If it isn't obvious already, why did the numbers change?

### Troubleshooting bugs

When we ask you to find and/or fix a bug, please tell us how the bug arose and how you fixed it, rather than just that you fixed it.

### Clarity and proofreading

Here are some "rules" we think are helpful for all types of writing: academic papers, markdown memos, and github comments.

> __Clarity__: Rule #4: No great paper—no matter how well constructed, brilliant, and well written—first emerged from the author’s printer in that form. It was rewritten at least 10 times. Rewriting is the true art of writing.

> __Proofreading__: Rule #2: The insights of your paper will first be judged by how you present them. If your paper is written in an unprofessional manner, your empirical work, mathematical proofs, and models will be viewed with initial skepticism.

From [The Ten Most Important Rules of Writing Your Job Market Paper](https://economics.harvard.edu/files/economics/files/tenruleswriting.pdf)

# Common challenges

Becoming an RP is a new and different challenge from what you have done before.

Here are a few common aspects of what is challenging:
1. There is no syllabus for research. When you are assigned a task in a class, the professor (hopefully) has a clear idea of what the answer is. In research, by definition we don't know the answer. Often we don't even know what the right question is! As such, we often will ask the wrong question or suggest next steps that turn out to be impractical. 
2. Ask more questions. We expect you to ask lots of questions as do your peer RAs; it is hard to do good work (at least in the collaborative approach that our lab takes) without asking questions.
3. Do not finish an assigned task at all costs; your time is a scarce resource. If a suggested task is taking excessive effort, we would not want you to push through at all costs. Instead, ask clarifying questions and propose alternative ways to achieve the objective. 
4. Sometimes you might go too fast. We expect you to go slow and check your work. For example, write unit tests and communicate what those tests were your readout.
5. Fixed costs. There are fixed costs to learning about the background that motivates the project and to the lab's highly-involved IT setup. You should feel good about time spent paying these fixed costs.

# Bottom Line: So what makes a good RP
_written by lab alum Theo Grayer as part of 2024 orientation_
1. _**High Fidelity:**_ we want to know we can trust the output you produce. This means taking the extra time to double check your code, output, and comments; being fluent in and able to defend the methodological choices you have made; and communicating places where numbers are soft and answers are uncertain. 
2. _**Working toward the bigger picture:**_ our jobs become easier and we think yours become more enjoyable when you are creatively answering research questions rather than completing tasks we define for you. In practice this means focusing on the ticket objective over its checkboxes, proposing and implemented next steps without PI input, and communicating the ways your work influences the larger project. 
3. _**Being a team player:**_ Sometimes you will be asked to work on things completely orthogonal to the project you are focused on but benefit the lab as a whole. Lab works best when we see this work as equally important and view ourselves as part of a research team rather than a collection of individual researchers.
