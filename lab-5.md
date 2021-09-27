## Batch job on HPRC
[Terra HPRC primer](https://hprc.tamu.edu/files/training/2021/Fall/TerraPrimer_HPRC_clusters_2021_fall.pdf)

### Batch job script
[Terra wiki](https://hprc.tamu.edu/wiki/Terra:Batch_Processing_SLURM)

An example of batch script:
```bash
#!/bin/bash

##NECESSARY JOB SPECIFICATIONS
#SBATCH --job-name=JobExample1       #Set the job name to "JobExample1"
#SBATCH --time=01:30:00              #Set the wall clock limit to 1hr and 30min
#SBATCH --ntasks=1                   #Request 1 task
#SBATCH --mem=8G                     #Request 8G per node
#SBATCH --output=Example1Out.%j      #Send stdout/err to "Example1Out.[jobID]"

module load BLAST+
blastp -query XXX.fasta -db XXX.db.fasta -out output.file
```
If we run a program that takes longer than 1 hour, we need to write a script and submit it to request the compute CPUs to run it. 

### Batch job management
Submit a batch script:
```bash
sbatch your.job.script.file.sh
```
Check submitted job status:
```bash
squeue -u username
```
Replace 'username' to your own user name.
Cancel a submitted job:
```bash
scancel jobID
```
Need to find the job ID using the `squeue` command. 

Some other functions can be found in the [Terra wiki](https://hprc.tamu.edu/wiki/Terra:Batch_Processing_SLURM).

### Practise - write a batch script for ClustalW and submit


## R introduction leftover
Continue with this [R tutorial](https://htmlpreview.github.io/?https://github.com/joshuayuanlab151/PLPA689/blob/main/week2/R-intro.html#data-and-data-structures)

### RNASeq data prep
1. Understand the experimental design.        
2. Check if the species or closely related species has a published reference genome.         
3. Decide what pipeline to use - read literature, use the most updated versions.