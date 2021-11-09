## Data
The example dataset for the class demo is in `/scratch/group/biosynlab/PLPA689/Proteomics/example`. Please copy it to your own scratch location, and run the following analysis.
```bach
mkdir $SCRATCH/projects/week11
cp -r /scratch/group/biosynlab/PLPA689/Proteomics/example $SCRATCH/projects/week11
```
The command `cp` only copy one file, if we need to copy the entire folder, we need `-r` means recurrence copy.

## Database prep
As we discussed, we need to remove the duplicated sequences in the protein database and add contaminant sequences. 
### Remove duplicated protein sequences
Let's start a compute node
```bash
srun --nodes=1 --ntasks-per-node=1 --mem=2G --time=01:00:00 --pty bash -i
```
Run CD-HIT
```bash
module load CD-HIT
cd-hit -c 1.0 -n 5 -i sample_database.fasta -o sample_database_nodup.fasta -d 0
```
`-c` sequence identity threshold, default is 0.9. Here we set it to 1, to remove the identical sequences.

We can check if there is difference before and after cleaning.
```bash
grep -c '>' sample_database.fasta
grep -c '>' sample_database_nodup.fasta
```

### Get contaminant sequence database
Two contaminant databases can be found from this site: http://www.matrixscience.com/help/seq_db_setup_contaminants.html.
One is from Max Planck with 250 sequences, and one is from global proteome machine with 116 sequences. Either one is good to use, we don't need to include them both.
```bash
module load WebProxy # allow the compute node to connect to internet
cd $SCRATCH/projects/week11/example
wget ftp://ftp.thegpm.org/fasta/cRAP/crap.fasta
```
Add label to contaminant sequence headers
```bash
sed 's/>/>contaminant_/g' crap.fasta > crap_labeled.fasta
```
### Generate a target-decoy database with contaminant sequences
We will use the program in OpenMS already installed as modules
```bash
module load OpenMS
DecoyDatabase -in sample_database_nodup.fasta crap_labeled.fasta -out sample_database_decoy.fasta -decoy_string decoy_
```
We can take a look the target-decoy database
```bash
grep -c '>' sample_database_decoy.fasta
grep '>' sample_database_decoy.fasta | head
```
Now that we have the database ready to search.

## Data QC
```bash
$SCRATCH/software/crux-4.0.Linux.x86_64/bin/crux param-medic ms2/*
```
This program examines the spectrum files to see how many spectra in there. We can determine if our data is good to use. The search takes a long time and will use many SUs, we don't want to waste our resources on bad data.

An example output for bad data
```bash
$SCRATCH/software/crux-4.0.Linux.x86_64/bin/crux param-medic bad/* --overwrite T
```
## Database search
We already installed the software last week in the `software`. We will use it for the database search. Besides spectrum files and protein database, the program needs a file for parameters, which can be downloaded from http://fields.scripps.edu/published/ProLuCID/projects2015_03_23_12_78271/search.xml.
```bash
wget http://fields.scripps.edu/published/ProLuCID/projects2015_03_23_12_78271/search.xml
```
We need to edit the `search.xml` to let it know the path of our database and our parameters. Do `vi search.xml`. Edit the line `    <database_name>/opt/applications/yates/dbase/UniProt_Human_sprot_11-08-2010_reversed.fasta</database_name>` to the path of our target-decoy database generated from the last step.

Let's write a batch script to submit the search.
```bash
#!/bin/bash
##ENRONMENT SETTINGS; CHANGE WITH CAUTION
#SBATCH --export=NONE                #Do not propagate environment
#SBATCH --get-user-env=L             #Replicate login environment

##NECESSARY JOB SPECIFICATIONS
#SBATCH --job-name=Prolucid       #Set the job name to "JobExample1"
#SBATCH --time=12:00:00              #Set the wall clock limit to 24 hrs
#SBATCH --ntasks=20                   #Request 20 task
#SBATCH --mem=2G                  #Request 2G per node
#SBATCH --output=out.%j      #Send stdout/err to "out.[jobID]"

module load Java # the compute nodes don't have java automatcially, need to set it up first.

java -Xmx1024M -jar $SCRATCH/software/prolucid13/ProLuCID1_3.jar \
$SCRATCH/projects/week11/example/ms2/ \
./search.xml \ 
20 
```
The output file `.sqt` are located on the folder we have the input ms2. We can move them all into a new folder
```bash
mkdir sqt
mv ms2/*sqt sqt
```