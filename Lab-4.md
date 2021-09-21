## Leftover from last class
### BLAST sequence against your own database
Open terminal and ssh into HPRC. Start an interactive session of compute node.
```bash
srun --nodes=1 --ntasks-per-node=1 --mem=2G --time=01:00:00 --pty bash -i
```
Let's still run the analysis in the folder we created last week.
```bash
cd $SCRATCH/projects/week3
```
Now, everyone should be in the week3 folder, when you do `ls`, it should show the files we created last week.

Sometimes we dont't want to BLAST our gene or protein of interest to uniprot, or those available on the HPRC. We can always create our own BLAST database. For example, I only want to BLAST the protein against Arabidopsis genome, we can download the Arabidopsis proteins from [TAIR](https://www.arabidopsis.org/) and make it as a BLAST database
```bash
wget https://www.arabidopsis.org/download_files/Sequences/TAIR10_blastsets/TAIR10_pep_20101214_updated

makeblastdb -in TAIR10_pep_20101214_updated -dbtype prot

blastp -query proteins.fasta -db TAIR10_pep_20101214_updated -out ./blast.results.tsv -evalue 1e-1 -outfmt 6
```

## Multiple sequence alignment (MSA)
[Clustal Omega](https://www.ebi.ac.uk/Tools/msa/clustalo/) is the online MSA tool provided by EMBL. The input should be a fasta file containing >2 sequences. MSA can let us understand the conserved motifs and relations among multiple sequences. For example, I want to find out the relationship of all 26 type A dye-type peroxidases: 

https://github.com/joshuayuanlab151/PLPA689/blob/main/Redox_peroxidase/DyPA.fasta

Copy all the sequences and run clustal omega.

Download the phylogenetic tree data and we will visualize it using Bioconductor package 'ggtree'. 

Open Rstudio and we will run all the R scripts there.

### Review - Bioconductor package installer

Bioconductor has its own installation method.

For example, here we are going the use a package called 'ggtree'. You can find its tutorial [here](https://guangchuangyu.github.io/ggtree-book/chapter-ggtree.html). It is a package that visualize phylogenetic trees.
```R
if (!requireNamespace("BiocManager", quietly = TRUE))
  install.packages("BiocManager")

BiocManager::install("ggtree")
```
All the Bioconductor packages should be installed in this way.

### Visualize the tree with ggtree

[R phylogenetic tree visualization 'ggtree' tutorial](https://htmlpreview.github.io/?https://github.com/joshuayuanlab151/PLPA689/blob/main/Redox_peroxidase/ggtree.html)

## No assignments for this week!