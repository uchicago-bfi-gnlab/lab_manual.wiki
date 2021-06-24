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
7. Pascal notes from running CRISM on RCC for strategic
    1. For PC, easier to use MobaXterm even if can connect using Powershell
    1. When log in, default directory is /home/pnoel
    1. Create `repo` directory there, so path is `/home/pnoel/repo`
    1. Clone both the strategic repo and lab_code, since strategic calls some code from lab_code
    1. Need to set up SSH token. Relevant links are above, but this step is a little finicky. 
    1. Once repo set up and in the relevant directory, launch interactive session. `sinteractive --account=pi-ganong --mem=32g --time=02:00:00`. Can ask for more mem (up to 64g we think) and more time. Asking for more time will result in it taking longer to get allocated the resources
    1. Load studio: `module load rstudio`, then open an studio session with `rstudio` 
    1. Type `exit` at terminal to exit interactive session, even after have shut down the Rstudio window
    1. For interactive coding, need to manually set the home directory (the shell scripts do this automatically with relative paths), i.e `setwd("home/pnoel/repo/strategic")`
    1. To run one particular shell script (not the master), run `[pnoel@midway2-login1 strategic]$ sbatch analysis/source/CRISM/sh_scripts/R_match_and_plot.sh`
    1. To run the master script, run instead `sh ...` rather than `sbatch`
    1. Terminal output from shell scripts is recorded in log files. The system sends emails from slurm with job number. This creates a log file in the directory from which the shell script is being run. Can read this with the command `cat slurm-######.out`

