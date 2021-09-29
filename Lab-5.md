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
#SBATCH --output=Out.%j      #Send stdout/err to "Out.[jobID]"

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
First, let's take a look how to run it:
```bash
module spider clustalw
# it will show the available version on terra, we can try the default version
module load ClustalW2
module list
# This will show the loaded program, ClustalW2/2.1-intel-2020a is the one get loaded.
```
Open the program help page:
```bash
clustalw2 -help
```
This will print clustalw2 help page on the screen like:
```txt


 CLUSTAL 2.1 Multiple Sequence Alignments


                DATA (sequences)

-INFILE=file.ext                             :input sequences.
-PROFILE1=file.ext  and  -PROFILE2=file.ext  :profiles (old alignment).


                VERBS (do things)

-OPTIONS            :list the command line parameters
-HELP  or -CHECK    :outline the command line params.
-FULLHELP           :output full help content.
-ALIGN              :do full multiple alignment.
-TREE               :calculate NJ tree.
-PIM                :output percent identity matrix (while calculating the tree)
-BOOTSTRAP(=n)      :bootstrap a NJ tree (n= number of bootstraps; def. = 1000).
-CONVERT            :output the input sequences in a different file format.


                PARAMETERS (set things)

***General settings:****
-INTERACTIVE :read command line, then enter normal interactive menus
-QUICKTREE   :use FAST algorithm for the alignment guide tree
-TYPE=       :PROTEIN or DNA sequences
-NEGATIVE    :protein alignment with negative values in matrix
-OUTFILE=    :sequence alignment file name
-OUTPUT=     :CLUSTAL(default), GCG, GDE, PHYLIP, PIR, NEXUS and FASTA
-OUTORDER=   :INPUT or ALIGNED
-CASE        :LOWER or UPPER (for GDE output only)
-SEQNOS=     :OFF or ON (for Clustal output only)
-SEQNO_RANGE=:OFF or ON (NEW: for all output formats)
-RANGE=m,n   :sequence range to write starting m to m+n
-MAXSEQLEN=n :maximum allowed input sequence length
-QUIET       :Reduce console output to minimum
-STATS=      :Log some alignents statistics to file

***Fast Pairwise Alignments:***
-KTUPLE=n    :word size
-TOPDIAGS=n  :number of best diags.
-WINDOW=n    :window around best diags.
-PAIRGAP=n   :gap penalty
-SCORE       :PERCENT or ABSOLUTE


***Slow Pairwise Alignments:***
-PWMATRIX=    :Protein weight matrix=BLOSUM, PAM, GONNET, ID or filename
-PWDNAMATRIX= :DNA weight matrix=IUB, CLUSTALW or filename
-PWGAPOPEN=f  :gap opening penalty
-PWGAPEXT=f   :gap opening penalty


***Multiple Alignments:***
-NEWTREE=      :file for new guide tree
-USETREE=      :file for old guide tree
-MATRIX=       :Protein weight matrix=BLOSUM, PAM, GONNET, ID or filename
-DNAMATRIX=    :DNA weight matrix=IUB, CLUSTALW or filename
-GAPOPEN=f     :gap opening penalty
-GAPEXT=f      :gap extension penalty
-ENDGAPS       :no end gap separation pen.
-GAPDIST=n     :gap separation pen. range
-NOPGAP        :residue-specific gaps off
-NOHGAP        :hydrophilic gaps off
-HGAPRESIDUES= :list hydrophilic res.
-MAXDIV=n      :% ident. for delay
-TYPE=         :PROTEIN or DNA
-TRANSWEIGHT=f :transitions weighting
-ITERATION=    :NONE or TREE or ALIGNMENT
-NUMITER=n     :maximum number of iterations to perform
-NOWEIGHTS     :disable sequence weighting


***Profile Alignments:***
-PROFILE      :Merge two alignments by profile alignment
-NEWTREE1=    :file for new guide tree for profile1
-NEWTREE2=    :file for new guide tree for profile2
-USETREE1=    :file for old guide tree for profile1
-USETREE2=    :file for old guide tree for profile2


***Sequence to Profile Alignments:***
-SEQUENCES   :Sequentially add profile2 sequences to profile1 alignment
-NEWTREE=    :file for new guide tree
-USETREE=    :file for old guide tree


***Structure Alignments:***
-NOSECSTR1     :do not use secondary structure-gap penalty mask for profile 1
-NOSECSTR2     :do not use secondary structure-gap penalty mask for profile 2
-SECSTROUT=STRUCTURE or MASK or BOTH or NONE   :output in alignment file
-HELIXGAP=n    :gap penalty for helix core residues
-STRANDGAP=n   :gap penalty for strand core residues
-LOOPGAP=n     :gap penalty for loop regions
-TERMINALGAP=n :gap penalty for structure termini
-HELIXENDIN=n  :number of residues inside helix to be treated as terminal
-HELIXENDOUT=n :number of residues outside helix to be treated as terminal
-STRANDENDIN=n :number of residues inside strand to be treated as terminal
-STRANDENDOUT=n:number of residues outside strand to be treated as terminal


***Trees:***
-OUTPUTTREE=nj OR phylip OR dist OR nexus
-SEED=n        :seed number for bootstraps.
-KIMURA        :use Kimura's correction.
-TOSSGAPS      :ignore positions with gaps.
-BOOTLABELS=node OR branch :position of bootstrap values in tree display
-CLUSTERING=   :NJ or UPGMA
```
Now, let's create a batch script in file `MSA.sh`.
```bash
vi MSA.sh
```
Put the following scripts in the 'MSA.sh' file.
```bash
#!/bin/bash

##NECESSARY JOB SPECIFICATIONS
#SBATCH --job-name=clustalw       #Set the job name to "JobExample1"
#SBATCH --time=01:30:00              #Set the wall clock limit to 1hr and 30min
#SBATCH --ntasks=1                   #Request 1 task
#SBATCH --mem=8G                     #Request 8G per node
#SBATCH --output=Out.%j      	#Send stdout/err to "Example1Out.[jobID]"

module load ClustalW2

clustalw2 -INFILE=Class2Prx.fasta -BOOTSTRAP
```
Submit the job:
```bash
sbatch MSA.sh
```
Check log file and output file. 

## R introduction leftover
Continue with this [R tutorial](https://htmlpreview.github.io/?https://github.com/joshuayuanlab151/PLPA689/blob/main/week2/R-intro.html#data-and-data-structures)

## RNASeq data prep
1. Understand the experimental design.        
2. Check if the species or closely related species has a published reference genome.         
3. Decide what pipeline to use - read literature, use the most updated versions.

## Assignment (Due Oct 6th 2021, 11 pm)
1. Phylogenetic tree with 2,000 bootstrap replicates. You can follow the recommended steps below:
* Find your favorite gene or protein, do a BLAST run against the database of your choice, save the top 50 hits into a fasta file (use the NCBI BLAST online version) - if you did this already for week3 assignment, you don't need to do it again, please use that result. 
* Run ClustalW and build phylogenetic tree with 2,000 bootstrap, and plot it with ggtree. 
* Please don't submit your plot by email, copy it into our HPRC shared folder `/scratch/group/biosynlab/PLPA689/week5`, and name your file as `firstname_lastname.tree.pdf`. 

2. Start thinking about what you want to do for your final project. Feel free to talk to me if you need my help. Nothing need to submit for this assignment. Some questions for you to think about:
* What's your research question?
* What type of data you have, transcriptome or proteome or both? Is there public available data you can use?
* For the organism/species you are interested in, does it have a reference genome? This is important because it determines what pipeline we should use.
* Can you find some publications to see how other groups analyze the same type of data? 