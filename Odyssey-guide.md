# RC Odyssey Setup Notes
## Preliminary
- Current shared folder is in /n/boslfs/LABS/chodorow_reich_lab 
- The shared folder used to be in n/mullainathan_lab

## Virtual Desktop (VDI) through Open OnDemand
VDI is used to run interactive jobs. The instructions on submitting batch jobs are on page 3.

1.Reference: 
https://www.rc.fas.harvard.edu/resources/documentation/virtual-desktop/
1. Connect to the VDI portal
   1. Connect to FASRC VPN vpn.rc.fas.harvard.edu through Cisco AnyConnect (https://cvpn.uchicago.edu/)
      - Username: RC account username
      - Password: RC account password
      - Verification code: Authentication code on DUO mobile
   1. Go to https://vdi.rc.fas.harvard.edu andOk enter RC credentials. Chrome or firefox are recommended.
   1. Go to “Interactive Apps” → “Odyssey Remote Desktop”.
      1. Enter memory, number of cores, time requested to the job
         - Among the three, the most important is to choose the right memory based on the job you wish to run. You don’t want to choose a low memory, which will cause your job to fail to run. Choosing a far too large memory is a moral hazard problem. The maximum memory on interactive mode is 16GB. Based my experiences, 8GB or 10GB are enough to run most jobs. For HAMP project, you may need to request the maximum memory 16GB to load and work on these large original data files.
         - Here is an example of the parameters you could choose -- memory 6GB, number of cores 1, allocated time 03:30:00 (HH:MM:SS).
      1. Choose Rstudio version. The current HAMP code uses R/3.3.3-fasrc01 Core.
         - You can also start a different version of R through terminal. 
         - For example, type module load centos6/0.0.1-fasrc01, module load R/3.2.0 and module load rstudio/0.98.1103-fasrc01 in terminal, then typing rstudio will start R 3.2.0.
      1. Specify the location of your R_LIBS_USER folder to be $HOME/apps/R:$R_LIBS_USER
   1. Click on the RStudio Icon on the desktop to start an interactive RStudio session
      - The desktop icons are unstable sometimes. There are a couple times that the wallpaper and icons are missing. The VDI folks are aware of the issue, and are working on a permanent fix. However, if this happens to you, open the terminal, load the R and Rstudio modules manually, and type rstudio to open RStudio from there.  


## Git

1. Reference: https://www.rc.fas.harvard.edu/resources/documentation/software/git-and-github-on-odyssey/
2. Connect to GitHub with SSH (Everything happening on NoMachine (https://help.github.com/articles/connecting-to-github-with-ssh/)
      1. Applications > System Tools > Terminal
      1. `ls -al ~/.ssh` (https://help.github.com/articles/checking-for-existing-ssh-keys/)
      1. ssh-keygen -t rsa -b 4096 -C "your\_email@example.com "(https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/)
    1. Press enter for all the following questions: this saves public key to default location and no need for a secure passphrase. We will overwrite any existing SSH key.
    1. clip < ~/.ssh/id_rsa.pub [This adds a new SSH key to your GitHub account](https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account/)
    1. There is a chance that the above clip command does not work. In this case, do the following: cat ~/.ssh/id\_rsa.pub And copy paste the printed key.
    1. ssh-add ~/.ssh/id\_rsa (This adds your SSH key to the ssh-agent)
    1. git clone git@github.com/ganong-noel/hamp-emp.git



## Running batch job

### How to Set Up

1. Reference:

https://www.rc.fas.harvard.edu/resources/running-jobs/

1. Open Terminal
2. Create a batch .sh file
   1. Move to a desired repository to save the batch file
   1. In terminal, type nano filename.sh
   1. For example. we can type in the following command. The time, cores, memory, module requested can be changed depending on the job we run.

e.g.
```
#!/bin/bash
#SBATCH -n 1 # Number of cores
#SBATCH -N 1 # Ensure that all cores are on one machine
#SBATCH -t 0-48:00 # Runtime in D-HH:MM
#SBATCH -p serial\_requeue # Partition to submit to
#SBATCH --mem=250000 # Memory pool for all cores (see also --mem-per-cpu)
module load R/3.2.0-fasrc01
module load mpc/1.0.2-fasrc03
module load nlopt/2.4.2-fasrc01
export R\_LIBS\_USER=$HOME/apps/R:$R\_LIBS\_USER
R CMD BATCH --quiet --no-restore --no-save master.R output\_file\_name.out
```
1. Ctrl + x to exit, y + Enter to save file

### Submitting the job
1. Type sbatch filename.sh to submit job
   1. This will give a job ID number
   1. squeue -l will show a list of current jobs running
   1. squeue -u <username> will show a list of current jobs belonging to that user
   1. sacct -j job\_ID\_number will show the current status of the submitted job
    1. We usually want to see RUNNING
    2. FAILED means something bad happened 😢 
  4. saact -j job\_ID\_number --format JobID, TotalCPU will show the time taken to complete the job