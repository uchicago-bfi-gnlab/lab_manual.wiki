# Cross language

[CodeAndData.pdf](https://web.stanford.edu/~gentzkow/research/CodeAndData.pdf) from gslab is a good starting place 

## Clarity and parsimony
* Your first priority should be for your code to be clearly written. 
* Good names are an essential part of clear code
  * Name functions, files and folders by what they do, not who wrote the code. 
  * Use `under_scores` and not `camelCase` nor `hyp-hens`
  * Only use comments when you cannot convey the information through well-named objects. See Chapter 7 of CodeAndData. 
* Conditional on being clear, parsimony is better. If you have copy-pasted twice, it is time to rewrite your code.
  * The [functions](https://r4ds.had.co.nz/functions.html) and [iteration](https://r4ds.had.co.nz/iteration.html) chapters of the R4DS textbook are helpful for learning how to write concise code.
* When filtering a data frame, use a new line for each filter condition (e.g. `filter(x, \n y)` and not `filter(x, y)`)

## Unit tests, parameters, clean execution
* Write unit tests of functions before you start writing code on a problem. See Chapter 8 of CodeAndData.
* Setting parameters
  * It is OK to temporarily hard code a parameter. Ultimately, all parameters should be sourced from a CSV
  * Include a unit test for every crucial output number. By crucial, we mean a parameter that has a big impact on our estimates. You decide what is crucial (it is somewhat subjective).
* Complete code shouldn’t throw warnings. If code does throw warning, have a comment explaining why.
* Review output carefully. View the data frame at every stage. 
* When using `summarise` or `mutate` you will often be tempted to use `na.rm = TRUE` to drop values that are NA. This is allowed but risky. When you do, add a unit test directly above that clarifies which columns have NA values and which do not, ideally with a description of why those columns have NA values.

## Joins
* Explicitly specify join keys
* Count the number of unique values of the join key in both source tables using `test_that` functions
* Use `anti_join()` to see which values will be dropped in each table from the join. Delete this once you are satisfied that you understand why these rows will be dropped.
* Count the number of unique values of the join key in the joined table using `test_that`

## When does my code need to meet these standards?
* Code which is merged to `master` needs to meet these standards. It is OK to be sloppier for exploratory work. However, it is useful to think about sloppy code in terms of creating [technical debt](https://en.wikipedia.org/wiki/Technical_debt).

# Language-specific
### R

Follow the [tidyverse](http://style.tidyverse.org) style guide
* [lintr](https://github.com/jimhester/lintr#project-configuration) checks for adherence to the style guide. More info on [automating lintr](https://github.com/ganong-noel/ra_manual/wiki/Automating-lintr-with-git-hooks)

See [this](https://github.com/ganong-noel/lab_manual/blob/master/examples/r_tips.md) internal guide for (among other sings) some tips on using `purrr` and on using `dplyr` joins.

Positional indexing to copy over a base rate:
* A clear way to do this is to use the `which` function and use a condition to identify the observation you're looking for.
* An example using a csv file that is in the uieip repo:
```
state_ui <- read_csv("analysis/input/ar539.csv") %>%
  transmute(state_abb = st,
            week = mdy(c2),
            state_ic = c3 + c4 + c5 + c6 + c7,
            state_cc = c8 + c9 + c10 + c11 + c12 + c13) 

state_ui %>%
  filter(year(week) >= 2020) %>%
  group_by(state_abb) %>%
  mutate(start_covid_ic = state_ic[which(week == ymd("2020-03-14"))],
         inc_ic_since_covid = state_ic - state_ic[which(week == ymd("2020-03-14"))])
```
* `start_covid_ic` is an example of copying over the base rate to a new column
* `inc_ic_since_covid` is an example of how you can directly incorporate the base rate in your calculation and not generate an extra column

Helpful resources
* R4DS [textbook](http://r4ds.had.co.nz)
* [`ViewPipeSteps()`](https://github.com/daranzolin/ViewPipeSteps) for double-checking intermediate output.

### Python 
Follow the [google](https://github.com/google/styleguide/blob/gh-pages/pyguide.md) style guide. 
* You might also find this [Hitchhiker's](http://docs.python-guide.org/en/latest/writing/style/) guide helpful.
* HARK is written for Python 2.7. However, they anticipate migrating to Python 3 in the future and so where possible please try to write your code to be Python 3 compatible. This cheatsheet compares Python 2 and Python 3.