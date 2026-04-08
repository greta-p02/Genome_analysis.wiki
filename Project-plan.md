# Overview
## Aim of the project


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
    * Post QC (QUAST, BUSCO, CheckM)
* Structural comparison between the two assembled genomes (MUMmer)

**2. Genome annotation:**

* Primary structural and functional annotation (Prokka)
* Refinement of the annotation (possible extra analysis)

**3. Synteny comparison with a closely related genome:**
* Dot plot creation and analysis (MUMmer)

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


# Project organization

