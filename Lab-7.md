## STAR aligner
[STAR 2.7.3a manual](http://gensoft.pasteur.fr/docs/STAR/2.7.3a/STARmanual.pdf)

STAR is already installed on Terra, we first can check its versions:
```bash
module spider STAR
# there are from 2.4.2a to 2.7.3a. We use the newest one
module load STAR/2.7.3a-GCC-8.3.0
```

### Build genome index
A folder to create genome index files should be created before hand. 
```bash
cd $SCRACTH/projects/RNAseq_example/genome
mkdir idx
```
Generate genome index using the fasta file and the gff file in the folder, with a batch job.
```bash
#!/bin/bash

##NECESSARY JOB SPECIFICATIONS
#SBATCH --job-name=indexgenome       #Set the job name to "JobExample1"
#SBATCH --time=01:30:00              #Set the wall clock limit to 1hr and 30min
#SBATCH --ntasks=14                   #Request 1 task
#SBATCH --mem=4G                  #Request 4G per node
#SBATCH --output=Example1Out.%j      #Send stdout/err to "Example1Out.[jobID]"

module load STAR/2.7.3a-GCC-8.3.0
STAR --runThreadN 14 \
--runMode genomeGenerate \
--genomeDir idx \
--genomeFastaFiles Ppersica_v2.0_chr1.fa \
--sjdbGTFfile Ppersica_2.0_chr1.genes.gff3 \
--sjdbGTFtagExonParentTranscript Parent \
--sjdbOverhang 100
```
`--runThreadN` specifies how many cores we want to use.    
`--runMode` indicates we run the genome index.    
`--genomeDir` output directory of the index files we want to store. The directory must be created.    
`--genomeFastaFiles` the path of fasta file. It can take multiple files too, separate by space.     
`--sjdbGTFfile` the path of gff file. It can be in .gtf or .gff format.      
`--sjdbGTFtagExonParentTranscript Parent` if using a gff format, need to provide this.    
`--sjdbOverhang` should be read length - 1.      
Takes ~2 min.

### Run STAR mapping
We use the trimmed reads we generated last week. 
```bash
#!/bin/bash

##NECESSARY JOB SPECIFICATIONS
#SBATCH --job-name=mapping       #Set the job name to "JobExample1"
#SBATCH --time=01:30:00              #Set the wall clock limit to 1hr and 30min
#SBATCH --ntasks=14                   #Request 1 task
#SBATCH --mem=8G                  #Request 2560MB (2.5GB) per node
#SBATCH --output=Example1Out.%j      #Send stdout/err to "Example1Out.[jobID]"

module load STAR/2.7.3a-GCC-8.3.0
STAR --runThreadN 14 \
--genomeDir genome/idx \
--readFilesIn 2_trim/trimmed_sample.pair1.truncated 2_trim/trimmed_sample.pair2.truncated \
--outFileNamePrefix 3_mapping/sample. \
--outSAMtype BAM SortedByCoordinate
```
It needs big memory. If you get errors like `(core dump)`, it means the program is running out of memory, then we need to request a bigger mem value.  

`--genomeDir` path to the folder stored genome index files.      
`--readFilesIn` read files in fastq format. Compressed files add `--readFilesCommand zcat`.      
`--outFileNamePrefix` folders to store output files needs to be created first. Output will be written in files with the given prefix.     
`--outSAMtype` output format. By default in sam format, but we want to output in a bam format because it saves space. 

It takes some time to run. For the full size fastq to map onto whole genome, it will take several hours, so remember to request more wall time when submitting your batch job.

## Gene Counting
[HTSeq-count manual](https://htseq.readthedocs.io/en/release_0.11.1/count.html)

We use HTSeq-count to quantify aligned reads at the gene level.
```bash
#!/bin/bash

##NECESSARY JOB SPECIFICATIONS
#SBATCH --job-name=count       #Set the job name to "JobExample1"
#SBATCH --time=01:30:00              #Set the wall clock limit to 1hr and 30min
#SBATCH --ntasks=14                   #Request 1 task
#SBATCH --mem=4G                  #Request 4G per node
#SBATCH --output=Example1Out.%j      #Send stdout/err to "Example1Out.[jobID]"

module load HTSeq
htseq-count \
--format=bam \
--order=name \
--stranded=no \
--type=gene \
--idattr=ID \
3_mapping/sample.Aligned.sortedByCoord.out.bam \
genome/Ppersica_2.0_chr1.genes.gff3 \
>& 4_count/sample.counts.txt \
2> 4_count/sample.log
```

## Assignment (Due next Wednesday)
Go to the share folder `/scratch/group/biosynlab/PLPA689/Peach_RNASeq`. Whole peach genome `Ppersica/Ppersica_298_v2.0.fa`, gene annotation file `Ppersica/Ppersica_298_v2.1.gene_exons.gff3`. Create genome index files for the whole genome and map RNASeq reads on it.

Run your assigned full-size samples over the whole peach genome for read mapping and HTSeq counting. Save your results in `/scratch/group/biosynlab/PLPA689/Peach_RNASeq`.    
`3_mapping` - mapping results.      
`4_count` - gene counts.     