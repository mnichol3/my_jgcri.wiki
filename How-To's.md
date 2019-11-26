# How to set up and run CEDS on PIC
## Preparation
### Set up PIC account
1. [Set up an account on IOPS & ICAM and request access to PIC](https://confluence.pnnl.gov/confluence/display/PIC/PIC+Account)
2. [Log into PIC](https://confluence.pnnl.gov/confluence/display/PIC/Logging+In+To+PIC)

### Set up CEDS repository and environment
1. Create a directory on either `/pic/projects/ceds` or `/pic/projects/GCAM` to hold your CEDS repository. For example:
```
$ cd /pic/projects/GCAM
$ mkdir <username>
$ cd <username>
```

2. Load R
```
$ module load gcc
$ module load R/3.3.3
$ module load git
```

3. Install the R packages that CEDS requires. A list of packages and their specific versions can be found in `CEDS/code/parameters/global_settings.R`. The best way to install the older versions of these packages is by [installing from source](https://support.rstudio.com/hc/en-us/articles/219949047-Installing-older-versions-of-packages) 

4. Clone the CEDS repository into your directory on PIC
```
$ git clone https://github.com/JGCRI/CEDS.git
```

5. Copy the [proprietary IEA energy statistics](https://github.com/JGCRI/CEDS/wiki/User_Guide#proprietary-energy-data) into the `CEDS/input/energy` directory

6. (Optional, for gridded data only) Download the [gridded proxy data from zenodo.org](https://zenodo.org/record/3249323#.Xd07e-hKhaQ) and [place the files in their respective `CEDS/input/gridding/` directories](https://github.com/JGCRI/CEDS/wiki/User_Guide#module-g-gridding)


### Set up CEDS job script PIC
From your working CEDS directory on PIC, use your favorite text editor to edit `dir_change.sh`
```
$ cd CEDS
$ cd exe/PIC-job-scripts
$ vim dir_change.sh
```

Change 'xxxxxxxx' to your working CEDS directory. Using the example directory created earlier, that would be `/pic/projects/GCAM/<username>/CEDS`. Save and close the file.

## Make CEDS Emissions
Unlike when being run locally, typing `make-xxx` into the terminal will not suffice for running CEDS on PIC. Instead, it must be submitted as a job and executed by the resource allocation system (SLURM). 

To make a single emissions species, navigate to `CEDS/exe/PIC-job-scripts` and open `make-xx.sh`. At the top of the file, there should be sbatch headers that look similar to this:
```
#!/bin/bash
#SBATCH -A ceds
#SBATCH -t 10:00:00
#SBATCH -N 1
#SBATCH -p shared
#SBATCH -n 1
#SBATCH --mail-user <email_address@host>
#SBATCH --mail-type END
``` 

Edit these lines to your liking. More information on sbatch & running job scripts can be found [here](https://confluence.pnnl.gov/confluence/display/RC/Creating+a+Job+Script). Save and close the file. 

To make the emissions species:
```
sbatch make-xxx.sh
```

The resource allocation system will take care of the rest. If you configured the `--mail-user` line of the file, you will receive an email notifying you when the job has finished running. 

To make all emission species:
```
$ bash submit-all-parallel.sh
```

## Other useful PIC commands
* To check on the status of your job:
```
$ squeue -u yourusername -p shared
```

* To run an interactive job on PIC, see [here](https://confluence.pnnl.gov/confluence/display/RC/Launching+Interactive+Jobs)


