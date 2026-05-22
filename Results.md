# 1. Genome assemblies

## PacBio reads assembly using Canu

The first step of the project was to assemble the genome using PacBio long-read sequences. To accomplish this, the genome was assembled using Canu (version 2.3) as it is adapted for long-read sequencing shotgun assemblies.

Code used for the assembly:

```bash
canu \
-p efaecium_pacbio_assembly \
-d $output \
genomeSize=3m \
maxThreads=4 \
useGrid=false \
-pacbio $rawdata
```

Option meanings:
* **-p** prefix for the output files
* **-d** output directory 
* **genomeSize** approximate size of the genome (3m choice was based on the paper where the assembly size was 2.77 mb)
* **maxThreads** max amount of threads to use
* **useGrid=false** internal Canu jobs are done sequentially using the allocated resources by SLURM
* **-pacbio** input of PacBio raw sequences

Internally Canu performs QC and trimming for the raw inputs. 

Data from the .report file generated from the assembly process:

| Stage | Reads | Bases | Explanation |
|---|---|---|---|
| Raw input | 100836 | 107080183 | That many sequences were input into the assembler |
| Overlapping sequences | 77120 | 424235527 | That many sequences had overlaps with other sequences, ~141× coverage |
| Non-overlapping sequences | 23716 | 44270436 | Discarded and not used in the assembly as they do not have overlaps|
| After trimming (trimmed reads) | 7594 | 59783655 | Number of reads that were trimmed |
| After trimming (unchanged reads kept) | 5065 | 42511857 | Number of reads that were kept as is |
| Final retained sequences (trimmed + unchanged) | 12659 | 102240457 | Sequences that survived trimming, all 100836 starting sequences were used for the trimming part|

We can see that a lot of sequences were lost during the trimming process. The sequences that were lost were either too short or had no overlapping sequences and that made them not useful for the assembly. Mainly non-overlapping sequences were discarded and by looking at the numbers it seems like a lot of reads were lost, however if we look at the bases, we can see that around 95% of initial bases were kept for the assembly process, so most of the input data was preserved after the QC and trimming.

Questions:

**1. What information can you get from the plots and reports given by the assembler (if
you get any)?**

Canu outputs a file that contains different histograms and tables that represent information of what happened to the data during all the different processes of assembly (read processing, trimming, unitigging, etc). You can find read lengths, bases, how many reads/bases were discarded and why (sequence length, overlaps...), there is information about k-mers, the histograms display sequence amount and length distributions.

**2. What intermediate steps generate informative output about the assembly?**

You can see informative statistics about correction, trimming, splitting and unitigging steps of the assembly. The correction and trimming parts provide information about how many reads were processed and how many reads were discarded due to being too short or having no overlaps. Unitigging statistics are also important as we can see how many of the overlapping reads were merged into contigs.

**3. How many contigs do you expect? How many do you obtain?**

The paper reported finding 15 contigs after assembly, so I was expecting to get 1 contig that would span over the whole chromosome and then around 10 more. After the assembly I obtained 9 contigs in total. One contig was the same length as reported in the paper (2.77mb)

**4. Do you expect the same result between different assemblers, for the same data? If you tried different assemblers, what differences do you see in the result and why do you think that is?**

I do not expect the same results from different assemblers. I did not try a different one for PacBio data, however different assemblers use different strategies for corrections, overlaps or contig construction, which may lead to different handling of the data and in the end - different assemblies. I would expect that the assemblies would not be completely different but I think they would definitely have some differences between them.

**5. What are the k-mers? What are the problems and benefits of choosing a small or a large k-mer?**

k-mers are k lentgh subsequences of a read (For example, sequence: ATCG, k=3, k-mers: ATC, TCG). 

Small k-mers:  
Benefit: many overlaps will be found and can connect sequences more easily, good for low coverage data  
Problem: less unique k-mers therefore the assembly process is more complicated. Also increses computational resources.

Large k-mers:  
Benefit: more unique k-mers, therefore there might be less false connections and more accurate  
Problem: needs more coverage, more prone to problems due to sequencing errors

**6. Some assemblers can include a read-correction step before doing the assembly. What is this step doing?**

It can correct wrong bases that might have been introduced due to sequencing errors. It compares overlapping sequences and replaces a base based on the consensus of all reads covering that genomic region. This can improve accuracy of the reads and increase reliability of constructed contigs.

## Nanopore + Illumina reads assembly using SPAdes (extra analysis)

To see how different data and assembler perform for the same organism, the genome was also assembled using a hybrid assembler SPAdes (version 4.2.0) which can combine long reads (Nanopore) and short reads (Illumina). SPAdes constructs a de Brujin graph from Illumina reads and then uses Nanopore reads to resolve repeats and complex regions. Combing both strategies can improve continuity and accuracy of the assembly as Illumina reads are more accurate but short and Nanopore reads are long but more error prone.

```bash
spades.py \
-t 2 \
-1 $rawdata_il1 \
-2 $rawdata_il2 \
--nanopore $rawdata_nan \
-o $output
```
Option meanings:
* **-t** number of cores that can be used
* **-1** forward Illumina reads 
* **-2** reverse Illumina reads
* **--nanopore** input of raw Nanopore data
* **-o** output directory

Questions:

**1. Which assembly is more suitable for downstream analyses? Why?**

Canu assembly is more suitable for downstream analyses as it was able to produce a contig that is the same length as was reported in the paper. Also the metrics of this assembly are better and overall it has less contigs. BUSCO score was pretty much the same for both assemblies, therefore I think going with the assembly that is less fragmented (Canu) is a better choice.

**2. What is the size of the largest contig of each assembly?**

Largest contig of Canu is 2763566 and largest contig of SPAdes is 840748 which means that Canu was able to produce a way longer continuous sequence which based on the paper should contain the whole bacterial chromosome.

**3. Which assembly do you think is more accurate?**

I think Canu is more accurate because it has assembled a whole chromosome and SPAdes assembly is fragmented. They both contain all the necessary BUSCOS but the structure of Canu is better.

**4. Compare total assembly length to known/expected genome size**

| Genome/Assembly | Assembly length (bp) |
|---|---|
| My assembly (Canu) | 3,135,564 |
| My assembly (SPAdes) | 3,134,737 |
| _E. faecium_ E745 strain (paper) | 3,168,410 |
| _E. faecium_ SRR24 strain (reference) | 2,919,198 |
| _E. faecium_ DSM 20477 strain | 2,672,229 |
| _E. faecium_ ISMMS_VRE_1 strain | 3,259,287 |

Comparing it to other assemblies we can see that considering just the length, my assemblies are pretty similar to others. It is especially very similar to the assembly length of the paper that the sequencing data is from. However just the length of the whole genome is not enough to determine if the assembly is good.

# 2. Evaluations of assemblies

## QUAST

QUAST (version 5.3.0) was used for evaluation of the assemblies. QUAST produces an html report of basic statistics about the assembly, like number of contigs, N50, L50 as well as other quality metrics. It also compares it to a reference genome to asses completeness and structure of the genome.

NCBI accession number for the reference genome: [GCF_009734005.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCF_009734005.1/) 

```bash
quast.py \
$assemblycanu \
$assemblyspades \
--labels Canu,SPAdes \
-r $reference \
--threads 2 \
-o $output
```

Option meanings:
* **--labels** names for different assemblies that will be shown in the report (in order of inputs)
* **-r** input of reference genome 
* **--threads** number of cores
* **-o** output directory

<img src="https://github.com/user-attachments/assets/7fecfd19-67c2-4f4c-ad78-c0cbed7acb7b" width="300">  

<img src="https://github.com/user-attachments/assets/ee510a1b-8a3b-4f94-8c55-aedbb4c080e1" width="600">

From looking at the report we can see that Canu was able to produce one long contig (which is what we expect from assembling a bacterial genome) of ~2.77 mb and SPAdes longest contig was only ~841 kb. Canu assembly also has a larger N50 value, which means the genome is probably less fragmented and assembled into longer continuous sequences compared to the SPAdes assembly. 

**7. How does your assembly compare with the reference assembly? What could have caused the differences?**

Most of the bases were aligned to the reference genome in both Canu and SPAdes assemblies. Canu assembly is a lot closer to the reference genome compared to SPAdes. The first contig of Canu assembly resembles a reference genome pretty closely length-wise (~2.77 mb), while SPAdes's longest contig was only ~841kb. However looking at the similarity statistics part of the report, it shows that based on the reference, there are 0 similar correct contigs and 63 similar misassembled blocks in both Canu and SPAdes assemblies. The difference between the assemblies and the reference might be due to the fact that the reference genome of _E. faecium_ is a different strain (SRR24) than what was used in the paper that produced sequencing data (E745). Because of that, this does not necessarily make the assembly incorrect, the differences that we see might be caused by the genomic rearrangements between different strains.

**8. Do you think your assembly is better/worse than the public one?**

I think SPAdes assembly is definitely worse than the rference assembly as it is much more fragmented and was unable to produce one long bacterial chromosome. Canu assembly might be pretty good, keeping in mind that there is no reference genome of this specific strain that was used in the study. The main chromosome length was close to the expected length. However, I do not think the assembly is better. One thing to keep in mind is that bacterial genomes are circular and this genome was assembled as a linear chromosome, therefore circularization would be needed to make the assembly more accurate. Also, the difference between strains makes the direct comparison more difficult.

## BUSCO

BUSCO (version 5.8.2) was used for further evaluation of the assemblies. BUSCO evaluates the assembly based on conserved orthologous genes that are expected to be found in a particular organism's genome.  
Here it was evaluated using Firmicutes phylum dataset of orthologous genes as _E. faecium_ belongs to this phylum. Phylum-level data was chosen for comparison instead of, for example, order because a phylum is more broad so the evaluation might be more stable.

```bash
busco \
-i $assemblycanu \
-c 2 \
-m genome \
-l firmicutes_odb10 \
-o canu_f \
--out_path $output
```

Option meanings:
* **-i** input of the assembly
* **-c** number of cores
* **-m** assesment mode
* **-l** BUSCO lineage dataset to be used
* **-o** prefix for folders and files
* **--out_path** output directory

**Canu**

<img src="https://github.com/user-attachments/assets/a7df04a9-ff11-4894-86fb-a4f21f0ddd20" width="400">

The results show that nearly all expected BUSCOS were found and almost all of them are single copy, which is good for a bacterial genome. 4 of them were duplicated and 2 were fragmented. This suggests a good overall completeness of assembly.

**SPAdes**

<img src="https://github.com/user-attachments/assets/a619c82b-fa46-4599-bd9a-d77568ba84d6" width="400">

Similar to the results of Canu assembly, SPAdes also demonstrate nearly all BUSCOS to be found, it even contains one more complete BUSCO than the Canu assembly and one fewer fragmented BUSCO.

# 3. Polishing the Canu assembly (extra analysis)

## Polishing

After evaluating the assemblies, Canu assembly was selected for downstream analyses. The next step was polishing the chosen assembly to improve its quality by correcting small mistakes in the sequences. For that Pilon (version 1.24) was used. Pilon uses short reads to improve the assemblies by correcting bases and small indels, therefore here Illumina paired-end short reads (the same sequencing data that was used for SPAdes hybrid assmbly) were used. For Pilon to make the corrections, first the short reads need to be mapped to the assembly. mem from bwa (version 0.7.19) was used to map the reads and SAMtools (version 1.22.1) were used to sort and index the mapped reads. 

Mapping of the reads:

```bash
bwa index $assemblycanu

bwa mem \
$assemblycanu $illumina1 $illumina2 -t 2 | samtools sort -@ 2 -o $output/canu_sorted.bam

samtools index -@ 2 $output/canu_sorted.bam
```

Option meanings:
* **-t** number of cores
* **-@** number of cores
* **-o** output file

Polishing with Pilon:

```bash
pilon \
--genome $assemblycanu \
--frags $bamfile \
--output 1_pilon_canu \
--outdir $output \
--changes \
--tracks \
--threads 2
```

Option meanings:
* **--genome** genome assembly
* **--frags** mapped and indexed Illumina reads
* **--output** prefix for outputs
* **--outdir** output directory
* **--changes** produces a file that contains information about changes that were made to the assembly
* **--tracks** writes files that are suitable for viewing in a genome browser
* **--threads** number of cores

## Assesment of the polishing

To asses the polishing step the same scripts of QUAST and BUSCO were ran on the new polished assembly produced by Pilon.

**QUAST**

<img src="https://github.com/user-attachments/assets/b3c3a9ae-8848-42fe-8c58-d236b0c6b5f8" width="250">
<img src="https://github.com/user-attachments/assets/db3ec106-14d8-440c-9068-aeb88a39f32e" width="600">

**BUSCO**

<img src="https://github.com/user-attachments/assets/597f4dba-0930-451c-ba4d-a4e923fecac2" width="450">

**Questions:**

**1.What types of corrections were made? and 2. How many corrections of each type were made?**

| Type | Amount | Explanation |
|---|---|---|
| SNP corrections | 37 | Single base substitutions (for example A to C) |
| Insertions | 193 | Small insertions where bases were added to the genome |
| Deletions | 37 | Small deletions where bases were removed from the genome |
| BreakFix | 3 | Continuity breaks were resolved |

**3. How did the quality of your genome change after polishing?**

I would say the quality of the genome changed very little as all the metrics from the QUAST are pretty much the same. The longest contig, N50 and total length of assembly became a few hundred bases longer. The number of indels when comparing to the reference genome went down from 533 to 444. BUSCO score improved as one more complete BUSCO and one fewer fragmented BUSCO were found. Even though the improvement is very little, it is still an improvement.

**4. Why do we typically use Illumina reads for polishing?**

Illumina reads offer a way higher base-level accuracy compared to long-read sequences. Long-reads are easier to assemble and they help to produce more contiguous assemblies as well as solve regions of repeated elements, however they are more prone to sequencing errors. Because of that short-reads can help fix small mistakes (like SNPs, indels, deletions) by mapping them back to the long-reads assembly.

**5. What does the polishing result tell you about the quality of your original assembly?**

I think the quality of the original assembly was already high as the polishing made only a few changes in total. Some small base changes and breaks were resolved and one BUSCO was fixed but no major changes.

# 4. Annotation of the assembly

The next step was to annotate the assembled and polished genome. Annotations are done to identify genomic features and also assign biological functions to the genes and proteins that were found. This later helps with interpretations of further analyses (here for the differential expression).

## Prokka

Prokka (version 1.14.5) was used to annotate the assembled genome. This tool is designed to make structural and functional annotations for prokaryotic genomes. It finds genomic features in the assembled DNA and assigns possible functions to the potential genes and other genomic elements based on sequence similarity. 

```bash
prokka \
$assemblycanu \
--outdir $output --force \
--prefix efaecium_annotate \
--locustag EFAEC \
--genus Enterococcus \
--species faecium \
--usegenus \
--cpus 2
```

Option meanings:

* **--outdir --force** output directory with an option to overwrite existing folder
* **--prefix** prefix for the files
* **--locustag** locus tag prefix
* **--genus** ganeus name of the organism
* **--species** species name of the organism
* **--usegenus** use genus-specific BLAST database
* **--cpus** number of cpus

**Questions:**

**9. What types of features are detected by the software? Would you trust the prediction of some features over others and why?**

CDS (protein coding sequences), rRNAs (ribosomal RNA), tRNAs (transporter RNA), tmRNAs (transfer-messenger RNA) and misc_RNAs (other RNA). I would trust the predictions of rRNAs and tRNAs most because they are among some of the most conserved sequences as their function is very important for survival of the organism. Because of that they are easier to find and identify correctly. CDS are found based on the similarity to existing coding sequences in the database therefore they might be less reliable if the protein is poorly characterized.

**10. How can you evaluate the quality of the obtained functional annotation?**

There is not one clear way to evaluate the functional annotations of a genome, however a good annotation should contain a high proportion of annotated genes compared to hypothetical proteins. If annotations for a reference genome or just closely related species exists, it is possible to check if the proteins found are consistent among these different annotations.

**11. How many features of each kind are detected in your contigs? Do you detect the same number of features as the authors? How do they differ?**

| Feature type | Count (this analysis) | Count (paper)
|---|---|---|
| CDS | 3065 | 3093 | 
| rRNA | 18 | 18 |
| tRNA | 70 | 70 |
| tmRNA | 1 | 1 |

This analysis detected the same amount of rRNAs, tRNAs and tmRNAs and the CDS count differed only by 28. This difference could have been caused by differences in annotation parameters or databases used, also a different version of Prokka was used for annotations here than in the paper.

**12. How many genes are annotated as ‘hypothetical protein’? Why is that so? How would you tackle that problem?**

 ```bash
grep "hypothetical protein" efaecium_annotate.tsv | wc -l
```
696 hypothetical proteins were found which means that Prokka was unable to assign a function to about 23% of found protein-coding sequences. This might be because the predicted genes do not have similar matches to proteins in databases. Another cause might be that the proteins are strain/species specific or are poorly characterized, novel proteins. This might be improved by using a reference fasta file containing trusted proteins that Prokka will use to first annotate with. Another way to improve this might be to use EggNOG to improve annotations.



## EggNOG

EggNOG (version 2.1.13) was run to improve the functional annotations of Prokka and try to minimize the number of CDS that were classified as hypothetical proteins. The program uses the EggNOG database and adds annotations based on orthologous groups and phylogenetic relationships. Since there were a lot of hypothetical unannotated proteins left after Prokka annotation, EggNOG might decrease that number. It provides gene names and descriptions for the proteins as well as GO terms, COG categories and KEGG pathway information.

DIAMOND was used for the sequence similarity search. It computes the alignments faster compared to BLAST and still maintains high sensitivity. 

```bash
emapper.py \
-i $annotatedcanu \
-o efaecium_eggnog \
--data_dir $database_dir \
--output_dir $output \
--cpu 2 
```

Option meanings:

* **-i** input file
* **-o** prefix for the output files
* **--data_dir** directory for the Diamond database
* **--output_dir** output directory
* **--cpus** number of cpus

After the EggNOG annotation, 330 genes were still left unannotated, however this still means that 367 more genes now have functional annotations. This indicates that EggNOG was able to improve the functional annotations and now only about 11% of proteins are left without functional annotations.

# 5. Synteny comparison with a closely related genome

Synteny was performed to compare genomes and their conserved gene order.

Synteny was compared to the previously mentioned reference genome. The strains of these two organisms are different. The study used the E745 strain while the reference genome belonged to SRR24 strain.

To compare the genomes, blastn form the BLAST (version 2.17.0) package was used.

```bash
makeblastdb -in $assemblycanu -dbtype nucl
makeblastdb -in $close_reference -dbtype nucl

blastn -outfmt 6 \
-db $close_reference \
-query $assemblycanu \
-out $output/blast_results.tab
```

Option meanings:

* **-in** input FASTA file
* **-dbtype** type of BLAST database to be created
* **-db** reference database used for the search
* **-query** search database
* **-out** output file

Synteny visualization was done using ARTEMIS software's ACT tool locally. This helps to visually evaluate and identify conserved regions and structural rearrangements. Conserved synteny may relate to similarity in genome organization and relatedness between two organisms.

<img src="https://github.com/user-attachments/assets/92e3befc-41ee-4bc8-a0d9-e7893fd1bfa8" width="700">
 
Explanations of the visualization:
* The numbers represent coordinates and positions in the genome
* Lines connect homologous regions between the genomes
* Blocks represent syntenic regions
* Criss-crossing lines represent inversions/translocations
* Red color represents homologous sequences that are aligned in the same direction
* Blue color represents homologous sequences that are aligned in opposite directions

Since it was too noisy to interpret the visualization, blast results were filtered by identity and alignment length (3rd and 4th columns of results file, respectively). It was filtered so that only hits with an identity of more than 99% and length of more than 5000 bases would be kept.

Command line used for the filtering of results:

```bash
awk '$3 > 99 && $4 > 5000' blast_results.tab > blast_filtered.tab
```

Visualization after filtering:

<img src="https://github.com/user-attachments/assets/7b9068fb-b67b-4afb-afd4-cc369da55ac4" width="700">

From the visualization we can see that some parts between the genomes are conserved. We can see 3 main red blocks where synteny is strong as the regions are not inverted and also two blue blocks which indicate inverted homolgous regions. Based on both plots we can see that the genetic content of the two organisms are highly similar and the synteny is quite conserved.

# 6. Differential expression analysis

## Pre-processing RNA-seq data

RNA-seq data consisted of short paired-end Illumina reads with 3 biological replicates for both conditions: rich medium (BHI) and human serum. BHI is used as a control condition. After sequencing, adapters are still untrimmed from the reads, it contains very small sequences and also the ends of the reads are of poorer quality. Because of that pre-processing is required.

To pre-process the reads, firstly FastQC (version 0.12.1) was used to asses the quality of raw Illumina reads. After that, trimming was done using Trimmomatic (version 0.39) to remove adapter sequences, low-quality bases and reads that are too short to improve overall read quality. After the trimming, FastQC was run again to see if the reads quality improved.

FastQC:

```bash
fastqc --threads 2 $file -o $outputBH
```

Option meanings:

* **-o** output directory
* **--threads** number of cores


Trimmomatic:

```bash
trimmomatic PE -threads 2 -phred33 \
$R1_local \
$R2_local \
${name}_1_paired.fastq.gz \
${name}_1_unpaired.fastq.gz \
${name}_2_paired.fastq.gz \
${name}_2_unpaired.fastq.gz \
ILLUMINACLIP:/sw/arch/eb/software/Trimmomatic/0.39-Java-17/adapters/TruSeq3-PE.fa:2:30:10 \
LEADING:3 TRAILING:3 \
SLIDINGWINDOW:4:15 MINLEN:36
```

Option meanings:

* **PE** paired-end input
* **-threads** number of cores
* **-phread33** quality score encoding type
* **ILLUMINACLIP** Illumina adapter sequences
* **LEADING** cut off bases from the beginning if the quality is below threshold
* **TRAILING** cut off bases from the end if the quality is below threshold
* **SLIDINGWINDOW* starts at the 5' end and then clips the reads once the average quality in the sliding window drops below threshold
* **MINLEN** remove the read if it is below specified length

FastQC generates report files that include information about qulaity, GC content, overrepresented sequences, GC content, length distribution, sequence duplication levels and more.

**Results of sample ERR1797972 (BHI) and ERR1797969 (human serum) before and after trimming:**

Per base quality contetn graphs:

| Read type | BHI (before) | BHI (after) | Human serum (before) | Human serum (after) |
|---|---|---|---|---|
| Forward | <img src="https://github.com/user-attachments/assets/335020ee-7e9f-475f-8aff-939d2bd24984" width="1200"> | <img src="https://github.com/user-attachments/assets/b665b909-b02d-4324-9b4c-283215765a95" width="1200"> | <img src="https://github.com/user-attachments/assets/f0a5f2f4-64de-447f-b775-2cab1e4cf8c6" width="1200"> | <img src="https://github.com/user-attachments/assets/8839100d-c324-4f99-9f38-1391ca3864d7"> |
| Reverse | <img src="https://github.com/user-attachments/assets/bc7d92b3-82d2-49f4-b1e4-b5d32d573951" width="1200"> | <img src="https://github.com/user-attachments/assets/948d47a6-e239-4030-9c5d-050f74e81801" width="1200"> | <img src="https://github.com/user-attachments/assets/b8ecb65d-b95e-4d61-b6b5-def33d09231d" width="1200"> | <img src="https://github.com/user-attachments/assets/c47a707e-08a0-4526-abdf-a7105e21fd50" width="1200"> |

Adapter content graphs:

| Read type | BHI (before) | BHI (after) | Human serum (before) | Human serum (after) |
|---|---|---|---|---|
| Forward | <img src="https://github.com/user-attachments/assets/54a4e224-8036-4049-ac44-1599e62739f1" width="1200"> | <img src="https://github.com/user-attachments/assets/f53131c0-4a12-4b2c-a91d-cb218f500901" width="1200"> | <img src="https://github.com/user-attachments/assets/12af0c37-f77d-4020-8ee5-98b490af5d64" width="1200"> | <img src="https://github.com/user-attachments/assets/ca5b810d-4773-4df0-869a-8e40d3a1c5d5" width="1200"> |
| Reverse | <img src="https://github.com/user-attachments/assets/092c36be-89cf-432b-afb6-9bbd504aef82" width="1200"> | <img src="https://github.com/user-attachments/assets/bcb3cc86-145c-4933-88c3-dbabbd60f186" width="1200"> | <img src="https://github.com/user-attachments/assets/1138ede5-f081-4125-8607-ba92594323e5" width="1200"> | <img src="https://github.com/user-attachments/assets/0b84b10f-78ff-455c-8806-3b0532d09b37" width="1200"> |

Questions:

**13. How is the quality of your data?**

Looking at the reports it is visible that the quality of reads was generally good to begin with and the main issue was the untrimmed adapters. The reports also flag sequence duplication levels and overrepresented sequences, however that is expected in RNA-seq data as here we capture the transcripts and it might lead to higher duplication levels because of highly expressed genes.

**14. What can generate the “fails” in FastQC that you observe in your data? Can these cause any problems during subsequent analyses?**

FastQC “fails” in the raw data were observed for per tile sequence quality, per base sequence content, sequence duplication levels, overrepresented sequences, adapter content, and per sequence GC content. I talked about overrepresented sequences and sequence duplication levels in the previous question, and they should not be a problem for further analyses as they are expected for this type of data. Adapter content means that the adapters are left after the sequencing and should be removed because they could impact mapping quality and cause bias for read counts later on. GC content in RNA-seq might be flagged because these are transcripts and not a whole genome, so highly expressed transcripts might skew the overall GC content percentage. Per base sequence content could be caused by the cDNA synthesis step and should also not be a problem as the biggest difference is seen at the beginning of the reads. 

**15. How many reads have been discarded after trimming?**

| Sample ID | Condition | Dropped read pairs (%) |
|---|---|---|
| ERR1797972 | BHI | 5.01% |
| ERR1797973 | BHI | 3.85% |
| ERR1797974 | BHI | 4.65% |
| ERR1797969 | Human serum | 4.13% |
| ERR1797970 | Human serum | 4.55% |
| ERR1797971 | Human serum | 5.60% |

Only a small fraction of reads (4-6%) were dropped from each sample. This agrees with the raw data QC results as it was shown that most of the reads are good quality. Most of the reads were retained after the trimming as either paired or unpaired reads.

**16. How can this affect your future analyses and results?**

After discarding reads, less sequences are left. This means that the coverage is lower and some lowly expressed genes might get lost, however that is the trade-off for higher quality data. After removing reads mapping accuracy should increase and also low quality reads can affect gene expression estimates. Since only very low percentage of reads were dropped, the results should not be affected. However, ~40% of reads that were retained were left unpaired and this could possibly make it harder to map the reads.

**17. How is the quality of your data after trimming?**

After the trimming it is visible that the adapters were removed and overall base sequence quality improved, therefore the data is ready to be used for further analysis.

**18. What quality threshold did you choose for the leading/trailing/slidingwindow parameters, and why?**

```bash
LEADING:3 TRAILING:3 \
SLIDINGWINDOW:4:15 MINLEN:36
```

Leading and trailing were set to 3 which means that bases below the quality threshold of 3 were removed from the beginning and end of the sequence. A threshold of 3 is supposed to represent low quality therefore not too much would be trimmed as the FastQC reports did not show that the data is poor. Because of that only very low quality bases (very probable that sequencing errors would happen there) were removed to preserve as much data as possible.  
Sliding window was set to 4 bases and the quality threshold was ser to 15. For each window of 4 bases an average quality was calculated and if it dropped below 15, the read was cut at that position and everything until the end of the read was removed. A short window of bases was chosen so that it would be more sensitive for ends of the reads and also a wider window could 'hide' errors because of the average score.  
Minlen discarded all the sequences that were shorter than 36 bases as very short reads are hard to map later on.

## Mapping the reads to the genome

After preparing the reads for further analysis, they were mapped to the assembled genome. mem from bwa (version 0.7.19) was used to map the reads and SAMtools (version 1.22.1) were used to sort and index the mapped reads. Mapping is needed to assign the reads to their genomic regions which will later be used by gene counting software.

```bash
bwa mem -t 2 \
$assemblycanu $R1 $R2 | samtools sort -@ 2 -o $output_bh/${name}_sorted.bam

samtools index -@ 2 $output_bh/${name}_sorted.bam
```

Option meanings:

* **-t** number of cores
* **-@** number of cores
* **-o** output file


To asses the quality of mapping, Qualimap (version 2.3) was used. 

```bash
qualimap bamqc \
-bam $file \
-outdir $output_bh/${name}_qualimap
```
Option meanings:

* **-bam** bam input file
* **-outdir** output directory

Report for mapping of BHI sequences (ERR1797972 sample):

<img src="https://github.com/user-attachments/assets/bd2a55f5-2b0d-4409-85ea-1602d1e7fefe" width="500">

Report for mapping of human serum sequences (ERR1797969 sample):

<img src="https://github.com/user-attachments/assets/1e88a550-9133-477d-a330-7e6788d9740f" width="500">

Overall the mapping quality seems good and can be used for counting the genes.

Questions:

**19. What percentage of your reads map back to your contigs? Why do you think that is?**

| Sample ID | Condition | Reads mapped to contigs (%) |
|---|---|---|
| ERR1797972 | BHI | 98.56% |
| ERR1797973 | BHI | 98.63% |
| ERR1797974 | BHI | 98.61% |
| ERR1797969 | Human serum | 98.22% |
| ERR1797970 | Human serum | 98.33% |
| ERR1797971 | Human serum | 98.26% |

Looking at the results we can see that 98-99% of reads from both conditions were mapped back to the contigs. This means that the assembly was good as the transcripts map back to their genomic locations. The very small percentage of unmapped reads that are left might be due to unremoved low-quality reads or maybe a part of assembly was not fully correct.

**20. What do you interpret from your read coverage differences across the genome?**

Mean coverage and SD from Qualimap:

| Sample ID   | Mean coverage | SD coverage |
|---|---|---|
| ERR1797972  | 845.5152× | 5081.3420× |
| ERR1797973  | 847.3444× | 5084.4979× |
| ERR1797974  | 766.0235× | 4502.3214× |
| ERR1797969  | 798.8906× | 28421.9706× |
| ERR1797970  | 903.6792× | 28988.8388× |
| ERR1797971  | 859.7364× | 29472.7305× |

We can see high mean coverage values in all samples and relatively they do not differ by that much. The biggest difference can be seen in SD of coverage where it is ~6 times higher in human serum samples than in BHI. This means that the distribution of coverage is highly uneven. This could be caused by big differences in gene expression levels and this could mean that in human serum some genes become very highly expressed compared to others. In BHI SD is much lower which could mean that gene expression levels are more even across the genome compared to the harsh conditions of human serum. 

**21. Do you see big differences between replicates?**

The differences between replicates are small. The mapping rates and coverage statistics are very similar between the three replicates of each condition with only minor variations. 

## Count analysis

Gene expression counts analysis was done using HTseq (version 2.1.2). Counts are needed to measure gene expression levels by counting how many reads map to each gene in the genome. Genes who have higher counts are usually more highly expressed than those with low counts. This is needed for later differential gene expression analyses.

```bash
htseq-count \
--format bam \
$sorted_bh $sorted_serum \
$annotation \
-r pos \
-s no \
-t CDS \
-i ID \
> $output/counts_output.txt
```

Option meanings:

* **-r** input file sorting
* **-s** i the data strand-specific or no
* **-t** which feature to count in the annotations file
* **-i** how to identify the features

Output file contains columns with counts for each sample and condition. This file is then used in Deseq2.

Question:

**22. What is the distribution of the counts per gene (plot a histogram of read counts per gene)? Are most genes expressed? How many counts would indicate that a gene is expressed?**

<img src="https://github.com/user-attachments/assets/d1928d9f-17c0-4e12-8c43-797f24a9deec" width="500">

For the histogram the counts were normalized using log as raw counts were very skewed. +0.1 was done to avoid getting a log(0). A bin at -1 can be seen, this bin represents genes with counts equal to 0 as log(0.1) = -1. Based on the histogram it can be seen that most of the genes are expressed and the expression is also a little skewed towards highly expressed genes. With each log the expression is about 10x higher than the log before.  
2957 out of 3065 genes were expressed in total between both conditions.

## DESeq2

To analyze differentially expressed genes between BHI and human serum, an R script was created using the DESeq2 package. The full R script can be found in the code folder. The goal of this analysis was to identify the genes that are significantly differentially expressed between the two conditions and also evaluate the biological meaning of those genes.

Firstly, the genes were filtered by their counts and only those with more than 10 counts were kept to reduce noise. 

plotMA function generates an MA plot where genes with no significant change in the gene expression cluster around 0 and the differentially expressed, upregulated or downregulated, genes in human serum will be plotted above/belove 0. The colored dots represent significant differentially expressed genes.

<img src="https://github.com/user-attachments/assets/0f7374e8-ba83-4497-afd5-1008dbe1ef6a" width="500">

From this plot we can see that a lot of genes are differentially expressed in human serum.

Volcano plot was also made to better visualize the genes with both high fold changes and significance.

<img src="https://github.com/user-attachments/assets/619c515d-d52a-4088-adeb-07920ca77d71" width="500">

It can be seen that most of the genes experienced about a 3-4 log change in expression but there are also genes whose expression changed nearly up to 9 folds.

After filtering the genes by significance (padj > 0.001) and fold change (log2 > 1 / log2 < -1), the heatmaps were made to see how the genes cluster together. Prokka and EggNOG annotations were added to identify the genes from their IDs, EggNOG gene names were used as EggNOG provided a fuller annotation list.

All significant differentially expressed genes:

<img src="https://github.com/user-attachments/assets/5d65141b-2cbb-4cc0-95ed-b61dcb6c1939" width="600">

Each row represents a significant diferentially expressed gene and each column represents samples that are grouped by condition. We can see clear clustering in the heatmap where genes that are upregulated in serum are downregulated in BHI and the other way around.

top 10 most upregulated and top 10 most downregulated genes:

<img src="https://github.com/user-attachments/assets/7bec92f8-9265-460d-827d-d379adc423e6" width="600">

After looking at only the most highly upregulated and downregulated genes, the same clustering pattern is visible as in the previous heatmap with all significant genes. The genes that are most highly expressed in BHI are involved in fatty acid biosynthesis, carbon metabolism and sugar uptake. The genes are important for growth and membrane synthesis as well as nutrient metabolism. The most highly expressed genes in human serum are all associated with purine biosynthesis. All of these genes belong to the same _pur_ operon that is responsible for converting phosphoribosyl pyrophosphate into inosine monophosphate which is the precursor of guanine and adenine.

Questions:

**23. If your expression results differ from those in the published article, why could it be?**

The paper found _pur_, _man_, _ptsL_, _pyr_, _algB_ genes to be among most highly expressed genes. After checking the expression levels in this analysis, _ptsL_ gene was not found as due to possible differences in gene annotations as there were a lot of genes associated with the PTS system found. _algB_ gene was not found either, however a _algC_ gene was found with a similar log fold change as reported in the paper. The small differences could be due to the difference in gene annotations which was confirmed earlier.

**24. How do the different samples and replicates cluster together?**

The different replicates between same conditions cluster together and samples from different conditions cluster separately. A clear clustering pattern can be seen.

**25. How did you sort your differential expression results? Why?**

The sorting was based on the thresholds that were stated in the paper. Genes were selected if they had an adjusted p-value (padj) below 0.001 and an absolute log2 fold change greater than 1.

```R
res_annot_sig <- subset(res_annot,
                 padj < 0.001 &
                 abs(log2FoldChange) > 1)
```

This filtering of results ensures that only significant results with meaningful expression changes (either upregulation or downregulation) are kept. The results were then sorted by log2 fold change from highest to lowest value to prioritize most highly expressed genes.

**26. Do you need a normalization step? What would you normalize against? Does DESeq do it?**

Normalization is needed for gene expression analysis and DESeq2 does it internally as the input is the raw counts so manual normalization is not needed. This step is important because the sequencing depth and sample size might differ between different samples and then DE might become biased. To normalize the counts DESeq2 uses median of ratios method and they account for sequencing depth and RNA composition between samples.

**27. What would you do to increase the statistical power of your expression analysis?**

The best way to increase the statistical power would be to get more biological replicates as it would help to better understand biological variations between conditions and samples, distinguish outliers between the replicates to be sure that they are or are not specific to that particular sample.

## COG categories for significant genes

COG (Cluster Of Orthologous Groups) categories assign a functional class for each protein based on their predicted biological function. They help to broadly classify proteins into categories which helps to compare functional differences between both conditions and see what processes are most prominent.

<img src="https://github.com/user-attachments/assets/dc8debc4-109c-4555-90d8-714044e81dfd" width="800">

|Letter|COGCategory|
|------|-----------|
|C|Energy production and conversion|
|D|Cell cycle control, cell division, chromosome partitioning|
|E|Amino acid transport and metabolism|
|F|Nucleotide transport and metabolism|
|G|Carbohydrate transport and metabolism|
|H|Coenzyme transport and metabolism|
|I|Lipid transport and metabolism|
|J|Translation, ribosomal structure and biogenesis|
|K|Transcription|
|L|Replication, recombination and repair|
|M|Cell wall/membrane/envelope biogenesis|
|O|Posttranslational modification, protein turnover, chaperones|
|P|Inorganic ion transport and metabolism|
|Q|Secondary metabolites biosynthesis, transport and catabolism|
|S|Function unknown|
|T|Signal transduction mechanisms|
|U|Intracellular trafficking, secretion, and vesicular transport|
|V|Defense mechanisms|
|-|Unannotated|

Most of the upregulated genes belong to 'carbohydrate transport and metabolism', 'replication, recombination and repair', 'inorganic ion transport and metabolism' and 'nucleotide transfer and metabolism' categories. Most downregulated categories are 'translation, ribosomal structure and biogenesis', 'lipid transport and metabolism', 'transcription' and 'cell wall/membrane/envelope biogenesis'. This could mean that _E. faecium_ in human serum stops prioritizing protein synthesis and growth, cell division while starting to express more genes that could help the organism adapt to the nutrient depleted environment. Higher levels of genes involved in replication and repair suggest that the organism tries to maintain its genomic integrity and cope with stress induced by human serum. 