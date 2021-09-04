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

