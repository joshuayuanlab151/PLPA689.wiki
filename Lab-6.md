Course materials are stored at the shared folder `/scratch/group/biosynlab/PLPA689/`. It includes:
```txt
Peach_RNASeq 
    Ppersica - peach reference genome, including sequence and gene annotation
    raw_data - raw fastq reads, full size
RNAseq_example - subset data for class demo
```

## data pre-processing for the class (A note for myself, please don't follow)
I subset only chromosome 1 from the genome and half of the reads to accelerate the running in class. I took my previously analyzed files and randomly extract 4M reads.
```bash
module load seqtk
seqtk sample -s100 T1-1_ATCACG_L007_R1_001.fastq.gz 4000000 > sample.R1.fq
seqtk sample -s100 T1-1_ATCACG_L007_R2_001.fastq.gz 4000000 > sample.R2.fq
mv *fq ../RNAseq_example/raw_data
# compress fq files
gzip sample.R1.fq
gzip sample.R2.fq
```

## FastQC
We can take a quick look at the example fastq file.
```bash
zcat sample.R1.gz | head
zcat sample.R2.gz | head
```
This should show the read sequences like this:
```txt
# pair 1
@HWI-1KL117:209:D1KVEACXX:7:1101:1676:1984 1:N:0:ATCACG
GGCTTCTGTGGCTTATGAGCTGGTGCGTCTTCTGGCTGCTGGTTTTGGGGTTCGGCATCCATGGCTGAGCTCTGGTTTGGTGCGACTGTGATCTCTGAGTC
+
@@@DBDD;DFFFFI?FBFHHEEF<?FEEFFIFFCCA@DGDEE@DFFBF>A;AFFIFEBDDD;@CCC@B@AABBBB>@98?98>99<>>>>:@@DA@#####
# pair 2
@HWI-1KL117:209:D1KVEACXX:7:1101:1676:1984 2:N:0:ATCACG
AGNCCTCATCAACAAANATGTCGGACTCAGAGATCACAGTCGCANNNNNCCANAGCNNNNNNNNNNNNNCNNNACCCCAAAACCAGCAGCCAGAAGACGCA
+
C@#4ADDDHHGBFBGI#2<AEGHH<GIGIIGG>DHCH@<?DFG'#####-.5#--5#############,###,,5?B@B88AB@AA38?B<A@A>?A###
```
Notice - the headers from the pair-end reads should be corresponding, and in the example sample order, otherwise the mapping software will have errors when we try to map them back to the genome.

## Get a copy of the files to your own directory
* copy the example folder
```bash
cd /scratch/group/biosynlab/PLPA689/
cp -r RNAseq_example $SCRATCH/projects/
```
Now, go to your own scratch folder, and you will see the entire `RNAseq_example` get copied to your projects folder.
```bash
cd $SCRATCH/projects
ls RNAseq_example
```
* Run fastQC to check the overall read quality
```bash
mkdir 1_fastQC
module spider fastq
module load FastQC
# check help page to see how to run this program
fastqc -h
```
Run FastQC program

We will create a batch job, `fastqc.job`:
```bash
#!/bin/bash

##NECESSARY JOB SPECIFICATIONS
#SBATCH --job-name=fastqc       #Set the job name to "JobExample1"
#SBATCH --time=01:00:00              #Set the wall clock limit to 1hr
#SBATCH --ntasks=1                   #Request 1 task
#SBATCH --mem=2G                  #Request 2G per node
#SBATCH --output=Example1Out.%j      #Send stdout/err to "Example1Out.[jobID]"

module load FastQC
fastqc -o 1_fastQC raw_data/*
```

It will output `.html` files for each read file. We can transfer it to local and read it. 

[How to understand FasQC report](https://hbctraining.github.io/Intro-to-rnaseq-hpc-salmon/lessons/qc_fastqc_assessment.html)

When running multiple fastQC on different read files, we can combine the output by multiQC. 

```bash
module spider multiqc # find out if the server have the tool
module load MultiQC/1.14-foss-2022b
multiqc 1_fastQC
```

## Trim adapters
We use [AdapterRemoval](https://github.com/MikkelSchubert/adapterremoval) program installed on Terra.
```bash
module spider AdapterRemoval
module purge
module load AdapterRemoval
cd $SCRATCH/projects/RNAseq_example
mkdir 2_trim
```

Run AdapterRemoval:

We will create a batch job, `trim.job`:
```bash
#!/bin/bash

##NECESSARY JOB SPECIFICATIONS
#SBATCH --job-name=removeadapt       #Set the job name to "JobExample1"
#SBATCH --time=01:00:00              #Set the wall clock limit to 1hr
#SBATCH --ntasks=1                   #Request 1 task
#SBATCH --mem=2G                  #Request 2G per node
#SBATCH --output=Example1Out.%j      #Send stdout/err to "Example1Out.[jobID]"

module load AdapterRemoval
AdapterRemoval --file1 raw_data/sample.R1.fq.gz --file2 raw_data/sample.R2.fq.gz --basename 2_trim/sample.trimmed
```
Output files:
```txt
sample.trimmed.discarded - low quality reads, are moved
sample.trimmed.settings - parameters used to run the program
sample.trimmed.pair1.truncated  - trimmed reads, pair1
sample.trimmed.pair2.truncated - trimmed reads, pair2
sample.trimmed.singleton.truncated - unmatch reads
```
### In-class practise
Run FastQC on the trimmed data. See if the quality stats get improved after trimming.

## Assignment (Due next Tuesday 11 pm)
We learned how to run FastQC and trimming on the small dataset. Now, everyone should be able to work on their own on the real world datasets. I have six samples, three replicates for each condition. You will need to cooperate with each other to take charge of one sample, and at the last session of this part, we will use your analyzed files for statistical analysis.

Raw reads - `/scratch/group/biosynlab/PLPA689/Peach_RNASeq/raw_data`.             
```txt
Bin - T1-1
Cooper - T1-2
Cheng - T1-3
Kainan - D3-1
Xiaohan - D3-2
Zhilin - D3-3
```
These are pair-end reads, so each sample has two files, you will need to do both of them. Run FastQC and AdapterRemoval on your sample.

Put your FastQC output in `/scratch/group/biosynlab/PLPA689/Peach_RNASeq/1_fastqc`.      
Put your trimming output in `/scratch/group/biosynlab/PLPA689/Peach_RNASeq/2_trim`.