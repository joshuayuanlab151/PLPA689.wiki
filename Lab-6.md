Course materials are stored at the shared folder `/scratch/group/biosynlab/PLPA689/`. It includes:
```txt
Ppersica - peach reference genome, including sequence and gene annotation
Peach_RNASeq - raw RNASeq fastq files, full size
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
Open an interactive batch session
```bash
srun --nodes=1 --ntasks-per-node=1 --mem=2G --time=01:00:00 --pty bash -i
```
Run FastQC program
```bash
mkdir 1_fastQC
module spider fastq
module load FastQC
fastqc -o 1_fastQC raw_data/*
```
It will output `.html` files for each read file. We can transfer it to local and read it. 

[How to understand FasQC report](https://hbctraining.github.io/Intro-to-rnaseq-hpc-salmon/lessons/qc_fastqc_assessment.html)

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
```bash
AdapterRemoval --file1 raw_data/sample.R1.fq.gz --file2 raw_data/sample.R2.fq.gz --basename 1_trim/sample.trimmed
```