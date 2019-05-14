### Kallisto

**Description:** This workflow takes as input a bam file for paired end data and a fasta file, the later of which can either be gz compressed or uncompressed. It will then go through the process of breaking the bam file into fastq files, making a kallisto index for the fasta, running kallisto quant and sorting/indexing the resulting pseuodbam from kallisto quant.

**inputs:**
1. bam file
2. fasta file
3. option flag stating strandedness

**outputs:**
1. abundance.h5
2. abundance.tsv
3. fusions.txt
4. pseudoalignments.sorted.bam/pseudoalignments.sorted.bai