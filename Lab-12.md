## Search output
We did database search last week and we will continue the rest of the pipelines to get spectral counts for the proteins.

The output format from prolucid is `.sqt` and output in the same folder of ms2 files. Let's move them into a new folder.
```bash
# in the folder contains week11, create a week12 directory
mkdir week12
# create a directory for sqt files
mkdir week12/sqt
# move all the search output sqt files to the new folder
mv week11/example/ms2/*sqt week12/sqt
```
Now all files end with sqt will be transferred to the `week12/sqt` folder.

## Peptide identification
We will use [Percolator](http://percolator.ms/) to filter the PSM. 

Open a interactive compute node:
```bash
srun --nodes=1 --ntasks-per-node=1 --mem=2G --time=01:00:00 --pty bash -i
```
Run Percolator from Crux
```bash
cd week12
mkdir percolator
$SCRATCH/software/crux-4.1.Linux.x86_64/bin/crux percolator --search-input concatenated --overwrite T --decoy-prefix decoy_ --output-dir percolator/ sqt/*.sqt
```
The output file `percolator.target.psms.txt` is the one we need to compute spectral counts.

## Spectral count
```bash
$SCRATCH/software/crux-4.1.Linux.x86_64/bin/crux spectral-counts \
percolator/percolator.target.psms.txt \
--output-dir ./count \
--measure RAW \
--protein-database ../week11/example/sample_database_decoy.fasta
```
Output spectral count is the file `spectral-counts.target.txt` in the count folder.

## Differential expression analysis
When we run LC-MS/MS for each biological replicate, we will get one spectral count file for each sample. Then we will have to combine them into a table, with sample IDs as column names and proteins IDs as row names. Here we use Xiaohan's data for the class demo, and the data is not published yet, so please get it from Terra and transfer it to your local computer. We will do the rest of the analysis using R packages.

Mac users, in your local terminal, `cd` to the place you want to put the count data.
```bash
scp netID@terra.tamu.edu:/scratch/group/biosynlab/PLPA689/Proteomics/count ./
```

MobaXterm users, go `/scratch/group/biosynlab/PLPA689/Proteomics/` this location and drag the count folder to your local computer.

R script to merge the count tables into one:
https://github.com/joshuayuanlab151/PLPA689/blob/main/week12/merge_count.R

It outputs count data table 'merged_count.csv' and a data design table 'Data design.csv'. And you will need to complete the design in excel.