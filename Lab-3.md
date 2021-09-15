## Using HPRC

[Terra HPRC primer](https://hprc.tamu.edu/files/training/2021/Fall/TerraPrimer_HPRC_clusters_2021_fall.pdf)

Log in to Terra - Instruction: https://hprc.tamu.edu/wiki/Terra:QuickStart#Accessing_Terra

Once you've logged in, you should see something like this:
```bash
Your current disk quotas are:
Disk       Disk Usage      Limit    File Usage      Limit
/home            131M        10G           137      10000
/scratch       55.48G         1T         62110     250000
Type 'showquota' to view these quotas again.
[username@terra2 ~]$ 
```
That means you are successfully in the system!

Let's review some linux commands and learn about the HPRC file system:
```bash
pwd
ls
cd $SCRATCH
ls
cd ~
pwd
```

Some must-know notes:
* Don'ts
```txt
1. Don't store data in the home directory
2. Don't run jobs in the login node
3. Don't install software if it is already available on module
4. Don’t use more then 8 cores on login nodes
5. Don’t use sudo command
6. Don't share your home directory and scratch directory to anyone
```
* Dos
```txt
1. Only do file management in login node 
2. Store data in the /scratch location
3. Connect to VPN if login off-campus
4. Ask HPRC help desk if anything needed, they usually response within an hour.
```

Software installed on Terra: https://hprc.tamu.edu/software/terra/

How to find an installed software?
```bash
module spider <name of wanted software>
```
For example, we want to see if BLAST is there:
```bash
module spider blast
```
You will see several BLAST software printed on the screen, `BLAST+` should be the one we need to use.

Try:
```bash
module list
```
This command shows you the loaded software, we haven't load any so it should print out empty.

To load a software:
```bash
module load BLAST+
```
The module name has to match exactly, otherwise there is an error. 

Now, try `module list` again, it will print out the software we just loaded. 

## Run BLAST through command line
First, go to your scratch directory and create a `week3` folder:
```bash
cd $SCRATCH
mkdir week3
cd week3
pwd
```
Let's download the proteins we want to blast, they are in a fasta file:
```bash
wget https://raw.githubusercontent.com/joshuayuanlab151/PLPA689/main/week3/proteins.fasta
```
We can check what the file looks like to make sure we download the correct file:
```bash
head proteins.fasta
# when you have many proteins in a file, a more common way, is to check if the file has the correct number of sequences in it
grep -c '>' proteins.fasta
```

**Important!** We don't run programs/software in the login node, we need to request to use computer nodes either through batch script or an interactive session. Here, for a short time usage, and not an intensive job, we can start an interactive session:
```bash
srun --nodes=1 --ntasks-per-node=1 --mem=2G --time=01:00:00 --pty bash -i
```
Here, we requested 1 CPU, with 2Gb of RAM and run for 1 hour using bash language. 

Now, We will BLAST these two proteins against Uniprot database. 
```bash
module load BLAST+
blastp -query proteins.fasta -db /scratch/data/bio/uniprot_sprot/2021_02/uniprot_sprot.fasta -out ./blast.results.txt -evalue 1e-10
```
`/scratch/data/bio/uniprot_sprot/2021_02/uniprot_sprot.fasta` is the database HPRC staff made for everyone to use. More databases can be find in the `/scratch/data/bio/`.

Tell me what are these two proteins are!

The default output format is a pairwise alignment file, which is great but will be too long to read if we BLAST over 10,000 proteins at once. A more common output format I used is a table format:
```bash
blastp -query proteins.fasta -db /scratch/data/bio/uniprot_sprot/2021_02/uniprot_sprot.fasta -out ./blast.results.tsv -evalue 1e-10 -outfmt 6
```
[An explanation on what column is what](https://www.metagenomics.wiki/tools/blast/blastn-output-format-6)

More BLAST command-line options can be found: https://www.ncbi.nlm.nih.gov/books/NBK279684/

## Run InterProScan
This program takes a higher memory to run, so we need to request more memory for the interactive session
```bash
srun --nodes=1 --ntasks-per-node=1 --mem=8G --time=01:00:00 --pty bash -i
```
Let's check what versions of interproscan we have on HPRC
```bash
module spider interproscan
```
The screen should print out:
```txt
  InterProScan:
----------------------------------------------------------------------------------------------------------
    Description:
      InterProScan is a sequence analysis application (nucleotide and protein sequences) that combines
      different protein signature recognition methods into one resource.

     Versions:
        InterProScan/5.28-67.0-intel-2018a
        InterProScan/5.29-68.0-intel-2018b-Python-2.7.15
        InterProScan/5.45-80.0-foss-2018b-Python-3.6.6
        InterProScan/5.50-84.0-foss-2018b-Python-3.6.6
```
I tested out all these four versions, and only the second one worked for me. So we will use that one:
```bash
module load InterProScan/5.29-68.0-intel-2018b-Python-2.7.15
```
Now it is ready to run. We will continue use the same fasta file to run interproscan:
```bash
interproscan.sh -i proteins.fasta -f tsv
```
An output will be written in file `proteins.fasta.tsv`.

### Assignments (Due Sep 21, 11 pm)
1. I will send each of you a fasta file with ~25 to ~150 protein sequences, please help me BLAST them against Uniprot database. Email me back you 'tsv' result tables. Please get your assigned files from here: https://github.com/joshuayuanlab151/PLPA689/blob/main/Redox_peroxidase

2. Get your favorite protein sequence, BLAST it against the database of your choice. Convert your blast result to fasta, and make a copy to our shared folder in HPRC (which I will create soon).
* Tip: a small online tool from NIH can be helpful to convert BLAST results: https://abs.cit.nih.gov/blast/