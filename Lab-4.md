Leftover from last class
## BLAST sequence against your own database
Sometimes we dont't want to BLAST our gene or protein of interest to uniprot, or those available on the HPRC. We can always create our own BLAST database. For example, I only want to BLAST the protein against Arabidopsis genome, we can download the Arabidopsis proteins from [TAIR](https://www.arabidopsis.org/) and make it as a BLAST database
```bash
wget https://www.arabidopsis.org/download_files/Sequences/TAIR10_blastsets/TAIR10_pep_20101214_updated

makeblastdb -in TAIR10_pep_20101214_updated -dbtype prot

blastp -query proteins.fasta -db TAIR10_pep_20101214_updated -out ./blast.results.tsv -evalue 1e-1 -outfmt 6
```

## Run multiple sequence alignment

Open Rstudio and we will run all the R scripts there.

## Bioconductor package installer
Different from CRAN, Bioconductor has its own installation method.

For example, here we are going the use a package called 'ggtree'. You can find its tutorial [here](https://guangchuangyu.github.io/ggtree-book/chapter-ggtree.html). It is a package that visualize phylogenetic trees.
```R
if (!requireNamespace("BiocManager", quietly = TRUE))
  install.packages("BiocManager")

BiocManager::install("ggtree")
```
All the Bioconductor packages should be installed in this way.

## Run multiple sequence alignment (MSA) with your favorite gene family
There is a web-based software, Clustral Omega (https://www.ebi.ac.uk/Tools/msa/clustalo/) from EMBL can do the MSA in one click.

## Visualize the tree with ggtree

