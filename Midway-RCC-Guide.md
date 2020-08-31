1. Request an account [here](https://rcc.uchicago.edu/accounts-allocations/request-account). Your account should be associated with `pi-ganong`.
2. Connect to the RCC using the guide [here](https://rcc.uchicago.edu/docs/connecting/index.html)
3. Clone the repo using SSH ([GiHub guide](https://docs.github.com/en/github/authenticating-to-github/connecting-to-github-with-ssh)). Although `git-lfs` is installed by default on the repo, you may need to `git lfs pull` in repos that use `git-lfs`
4. A guide on how to run jobs is [here](https://rcc.uchicago.edu/docs/using-midway/index.html)
5. Midway has a number of R packages pre-installed. Note that you are not able to update packages from within an interactive session. Instead, launch an R session from a login node, and install packages there as needed. e.g. to update dplyr
``` 
module load R
R
install.packages("dplyr")
q()
```
6. Do not try to run parallelised computations from within RStudio in an interactive session. This will just lead to memory errors and sadness.
