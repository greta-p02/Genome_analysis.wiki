# Overview
## Aim of the project

To assemble the genome of _Enterrococus faecium_, evaluate differentially expressed genes and identify essential genes in human serum conditions as well as evaluate the antibiotic resistance potential.

The project is based on the paper [_RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant Enterococcus faecium during growth in human serum_](https://pmc.ncbi.nlm.nih.gov/articles/PMC5699109/) by Zhang et al. (2017)
## Goals
1. Assemble the genome of _Enterrococus faecium_ using short-read and long-read sequencing reads;
2. Annotate the assembled genome of _Enterrococus faecium_;
3. Compare the synteny of assembled genome with an (organism) reference genome;
4. Analyze differential RNA expression of _Enterrococus faecium_ in human serum
5. Evaluate antibiotic resistance potential of _Enterrococus faecium_ (possible extra analysis)
6. Identify essential genes for growth in human serum based on the Tn-Seq data analysis (possible extra analysis)

## Data used in the project

* DNA sequencing data:
    1. PacBio reads (Pacific Biosciences RS II SMRT technology)
    2. MinION 2D reads (MinION system with R7 flowcell chemistry (Oxford Nanopore Technologies))
    3. Illumina reads (Illumina HiSeq 100 bp paired-end sequencing)
* RNA-seq data:
    1. Illumina reads (Illumina HiSeq 2500 paired-end sequencing)
* Tn-seq data:
    1. Illumina reads (Illumina HiSeq 2500 single-end sequencing)
# Analyses plan

**1. Genome assembly:**
* With PacBio reads:
    * Pre-assembly inspection (SeqKit)
    * Assembly (Canu)
    * Polishing with Illumina reads (BWA, SAMtools)
    * Polishing (Pilon)
    * Post QC (QUAST, BUSCO, CheckM)
* With Nanopore + Illumina reads:
    * Pre-assembly inspection of Nanopore reads (SeqKit)
    * Illumina reads QC (FASTQC)
    * Illumina reads trimming (Trimmomatic)
    * Illumina reads QC after trimming (FASTQC)
    * Assembly (SPAdes)
    * Polishing (Pilon)
    * Post QC (QUAST, BUSCO, CheckM)
* Structural comparison between the two assembled genomes (MUMmer)

**2. Genome annotation:**

* Primary structural and functional annotation (Prokka)
* Refinement of the annotation (possible extra analysis)

**3. Synteny comparison with a closely related genome:**

* Blast search (BLASTn)
* Visualization (Artemis)

**4. RNA-Seq reads alignment against the assembled genome:**
* RNA-seq reads QC (FASTQC)
* Trimming of the reads (Trimmomatic)
* QC after trimming the reads (FASTQC)
* Mapping assembled genome and RNA-seq reads (BAM)
* Processing (SAMtools)
* Read counting (HTSeq)
* Could be used for refining annotation (possible extra analysis)

**5. Differential expression analysis between rich medium and heat-inactivated serum conditions:**
* R script (Deseq2 R module)

**6. Evaluate antibiotic resistance potential (possible extra analysis)**

**7. Identify essential genes for growth in human serum based on the Tn-Seq data analysis (possible extra analysis)**



# Time plan

| Analysis | Software | Input | Output | Time | Due date |
|---|---|---|---|---|---|
| PacBio reads inspection | SeqKit | .fastq.gz | .txt | <2 min (?) | 04-15 |
| PacBio assembly | Canu | .fastq.gz | .fasta | ~2.5 h | 04-15 |
| Post QC | QUAST, BUSCO | .fasta | .html / .txt | <15 min / <15 min (?) | 04-15 |
| Illumina QC + trimming + post trimming QC | FASTQC, Trimmomatic | .fastq.gz | .html / .fq | ~10 min / ~50 min | 04-17 |
| Mapping Illumina reads | BWA, SAMtools | .fasta, .fq | .sam / bam | ~30 min / ~30 min (?) | 04-17 |
| Polishing | Pilon | .fasta, .bam | .fasta | ~2 h (?) | 04-19 |
| Post QC | QUAST, BUSCO | .fasta | .html / .txt | <15 min / <15 min (?) | 04-21 |
| Nanopore reads inspection | SeqKit | .fastq.gz | .txt | <2 min (?) | 04-21 |
| Nanopore + Illumina assembly | SPAdes | .fastq.gz | .fasta | ~2 h | 04-23 |
| Post QC | QUAST, BUSCO | .fasta | .html / .txt | <15 min / <15 min (?) | 04-23 |
| Polishing | Pilon | .fasta, .bam | .fasta | ~2 h (?) | 04-25 |
| Post QC | QUAST, BUSCO | .fasta | .html / .txt | <15 min / <15 min (?) | 04-25 |
| Comparison of genomes | MUMmer | .fasta, .fna | .png | <5 min | 04-27 |
| Genome annotation | Prokka, EggNOG-mapper | .fasta | .gff | <5 min / 13 h | 04-27 |
| Synteny comparison | BLASTn, Artemis | .fasta, .fna | .tsv / .png | <1 min | 04-27 |
| RNA-seq Illumina QC + trimming + post QC | FASTQC, Trimmomatic | .fastq.gz | .html / .fq | ~10 min / ~50 min | 04-27 |
| Mapping of assembled genome and RNA-seq | BWA | .fasta, .fq | .sam | ~30 min | 04-28 |
| Processing of mapping | SAMtools | .sam | .bam | ~30 min (?) | 04-28 |
| Reads counting | HTSeq | .gff, .bam | .readcount.txt | ~2–7 h | 05-05 |
| Differential expression | DESeq2 | .readcount.txt | .png | - | 05-09 |
| Antibiotic resistance evaluation | ? | ? | ? | ? | 05-13 (extra) |
| Essential gene analysis | ? | ? | ? | ? | 05-18 (extra) |

# Project organization

This is an idea of how the files will be organised:

![alt](https://github.com/greta-p02/Genome_analysis/blob/main/images/file_organisation.png)