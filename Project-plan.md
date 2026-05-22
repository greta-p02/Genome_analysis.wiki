# Overview
## Aim of the project

To assemble and annotate the genome of _Enterococcus faecium_ and evaluate differentially expressed genes in BHI and human serum.

The project is based on the paper [_RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant Enterococcus faecium during growth in human serum_](https://pmc.ncbi.nlm.nih.gov/articles/PMC5699109/) by Zhang et al. (2017)
## Goals
1. Assemble the genome of _Enterococcus faecium_ using short-read and long-read sequencing reads;
2. Annotate the assembled genome of _Enterococcus faecium_;
3. Compare the synteny of assembled genome with an (organism) reference genome;
4. Analyze differential RNA expression of _Enterococcus faecium_ in human serum

## Data used in the project

* DNA sequencing data:
    1. PacBio reads (Pacific Biosciences RS II SMRT technology)
    2. MinION 2D reads (MinION system with R7 flowcell chemistry (Oxford Nanopore Technologies))
    3. Illumina reads (Illumina HiSeq 100 bp paired-end sequencing)
* RNA-seq data:
    1. Illumina reads (Illumina HiSeq 2500 paired-end sequencing)

# Analyses plan

**1. Genome assembly:**
* With PacBio reads:
    * Assembly (Canu)
    * Mapping with Illumina reads (BWA, SAMtools)
    * Polishing (Pilon)
    * Post QC (QUAST, BUSCO)
* With Nanopore + Illumina reads:
    * Assembly (SPAdes)
    * Post QC (QUAST, BUSCO)
* Structural comparison between the two assembled genomes (MUMmer)

**2. Genome annotation:**

* Primary structural and functional annotation (Prokka)
* Refinement of the annotation (EggNOG)

**3. Synteny comparison with a closely related genome:**

* Blast search (BLASTn)
* Visualization (ACT)

**4. RNA-Seq reads alignment against the assembled genome:**
* RNA-seq reads QC (FASTQC)
* Trimming of the reads (Trimmomatic)
* QC after trimming the reads (FASTQC)
* Mapping assembled genome and RNA-seq reads (BAM)
* Processing (SAMtools)
* Read counting (HTSeq)

**5. Differential expression analysis between rich medium and heat-inactivated serum conditions:**
* R script (Deseq2 R module)


# Time plan

| Analysis | Software | Input | Output | Time | Due date |
|---|---|---|---|---|---|
| Illumina QC + trimming + post trimming QC | FASTQC, Trimmomatic | .fastq.gz | .html / .fq | ~10 min / ~50 min | 04-15 |
| PacBio assembly | Canu | .fastq.gz | .fasta | ~2.5 h | 04-15 |
| Post QC | QUAST, BUSCO | .fasta | .html / .txt | <15 min / <15 min (?) | 04-15 |
| Mapping Illumina reads | BWA, SAMtools | .fasta, .fq | .sam / bam | ~30 min / ~30 min (?) | 04-17 |
| Polishing | Pilon | .fasta, .bam | .fasta | ~2 h (?) | 04-19 |
| Post QC | QUAST, BUSCO | .fasta | .html / .txt | <15 min / <15 min (?) | 04-21 |
| Nanopore + Illumina assembly | SPAdes | .fastq.gz | .fasta | ~2 h | 04-23 |
| Post QC | QUAST, BUSCO | .fasta | .html / .txt | <15 min / <15 min (?) | 04-23 |
| Comparison of genomes | MUMmer | .fasta, .fna | .png | <5 min | 04-27 |
| Genome annotation | Prokka, EggNOG-mapper | .fasta | .gff | <5 min / 13 h | 04-27 |
| Synteny comparison | BLASTn, Artemis | .fasta, .fna | .tsv / .png | <1 min | 04-27 |
| RNA-seq Illumina QC + trimming + post QC | FASTQC, Trimmomatic | .fastq.gz | .html / .fq | ~10 min / ~50 min | 04-27 |
| Mapping of assembled genome and RNA-seq | BWA | .fasta, .fq | .sam | ~30 min | 04-28 |
| Processing of mapping | SAMtools | .sam | .bam | ~30 min (?) | 04-28 |
| Reads counting | HTSeq | .gff, .bam | .txt | ~2–7 h | 05-05 |
| Differential expression | DESeq2 | .readcount.txt | .png | - | 05-09 |


# Project organization

This is an idea of how the files will be organised:

<img width="542" height="247" alt="image" src="https://github.com/user-attachments/assets/90686bdb-6463-491c-9de6-a13e9ae9108d" />

All the scripts that were run during the project are saved in the code directory and all the results are saved in the results directory that has a folder for each different analysis that was done. The data folder contains most important files like trimmed reads, assembled genomes, annotations for the genome, reference genome assembly and annotations and more. 