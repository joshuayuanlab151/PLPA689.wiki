## Continue with last week
### Visualization of mapping results
We output the alignments into a binary SAM format - `.bam`, where the file cannot open directly. We need to use a software called [samtools](http://www.htslib.org/) to help us view the bam files.
```bash
# first we load the samtools into our environment
module load SAMtools
# view bam files
samtools view sample.Aligned.sortedByCoord.out.bam | head
```
The first 10 lines from the bam files will be printed on the screen like:
```txt
HWI-1KL117:209:D1KVEACXX:7:2316:11789:99182	99	Pp01	275	255	101M	=	562	349	CAACAATATCCGTCTGTACAGTGGGCTAGGGTTGGCTAGAACAAAGGCAAGATGTGACCAATTTGATTGAAAAAAGTATAAGAATTCAAATTAGAGATTGA	?@?DDDDD?CFF2<:C4?@DH?FFFFD@8?A*??CCGGDFD499BF<(?BCBFF7@FF).=CE;@ECE:)7=B(3=6>>>BBBBBBBB>A;AAA:@#####	NH:i:1	HI:i:1	AS:i:155	nM:i:3
HWI-1KL117:209:D1KVEACXX:7:2316:11789:99182	147	Pp01	562	255	4S62M35S	=	275	-349	AACAAAAAATTTTTAAAAAAAAAAAAAAAAACTGATTCAATAATAAATGTCTGTACCGTGAGCTAGCCAACCCTAGCCCACTGTACAGACGGATATTGTTG	##################B@508?>95=777CA;G@A;EHGHG@;AHFBB=4BB7D?99?>DBBB:)?)*F;GE;?+;FCGEHACCAA?C?DHBFFDB@BB	NH:i:1	HI:i:1	AS:i:155	nM:i:3
```
We can also use a genome browser to visualize this results, but first we need to create an index for bam file:
```bash
samtools index sample.Aligned.sortedByCoord.out.bam
```
An `sample.Aligned.sortedByCoord.out.bam.bai` will be created. 

Now we can go to Terra portal (https://portal.hprc.tamu.edu/) to open an interactive session of IGV. Load the genome.fasta under the `load genome` section. Load the bam file and gff3 file under the `load file` section. The aligned reads will show up on the genome browser.

## Differential expression analysis - DESeq2
You can find the detailed tutorial here: 
http://bioconductor.org/packages/devel/bioc/vignettes/DESeq2/inst/doc/DESeq2.html

I created an R script for you to start, the only thing you need to do is to change the path to let the program find your files.

## No assignment this week