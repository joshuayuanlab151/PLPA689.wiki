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

We will BLAST these two proteins against Uniprot database. 
```bash
module load BLAST+
blastp -query ecoli.fasta -db /scratch/data/bio/uniprot_sprot/2021_02/uniprot_sprot.fasta -out ./blast.results.txt -evalue 1e-10
```
`/scratch/data/bio/uniprot_sprot/2021_02/uniprot_sprot.fasta` is the database HPRC staff made for everyone to use. More databases can be find in the `/scratch/data/bio/`.

Tell me what are these two proteins are!


### No assignments for the week!