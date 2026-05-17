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

Options meanings:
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

The genome was also assembled using a hybrid assembler SPAdes (version 4.2.0) which can combine long reads (Nanopore) and short reads (Illumina).

## Data QC for Illumina

Forward

<img width="698" height="317" alt="image" src="https://github.com/user-attachments/assets/2a1c1f85-022f-49a5-8af4-ea0d7a947ff6" />
<img width="1066" height="771" alt="image" src="https://github.com/user-attachments/assets/2f380098-2fcf-4dc1-9d3c-b84f7dc023cc" />


Reverse

<img width="778" height="375" alt="image" src="https://github.com/user-attachments/assets/e45d8559-d172-4716-bc86-ab92f8452378" />
<img width="1040" height="742" alt="image" src="https://github.com/user-attachments/assets/46984e2c-5768-4611-849a-fea0e0f6716f" />


## SPAdes

# 2. QC of assemblies

### QUAST

<img width="508" height="518" alt="image" src="https://github.com/user-attachments/assets/2651cfea-231d-4574-9be5-6a9d0e0062b3" />
<img width="453" height="450" alt="image" src="https://github.com/user-attachments/assets/80e867b6-5be0-45cb-9a71-4cb6365212d7" />

### BUSCO Canu

<img width="638" height="417" alt="image" src="https://github.com/user-attachments/assets/834abd94-9d4e-4779-b56b-4096bd699f8f" />

### BUSCO SPAdes

<img width="627" height="407" alt="image" src="https://github.com/user-attachments/assets/06cd465d-7594-46cc-a2ad-ce8380efd12d" />

### MUMmer

Canu against ref

<img width="605" height="608" alt="image" src="https://github.com/user-attachments/assets/602f5eb2-7ee7-4795-8efa-b4083e2d153e" />

SPAdes against ref

<img width="605" height="606" alt="image" src="https://github.com/user-attachments/assets/09894e0b-8d96-4492-9b7c-f8b8f8356a87" />

Canu against SPAdes

<img width="607" height="602" alt="image" src="https://github.com/user-attachments/assets/e43f2835-1197-4a15-8b2c-061b1fc3ba6c" />

###Polishing Canu assembly

## QUAST

<img width="452" height="413" alt="image" src="https://github.com/user-attachments/assets/27078fdb-b98f-41dd-9c88-fbe37803415c" />

<img width="452" height="452" alt="image" src="https://github.com/user-attachments/assets/2c6ceebe-c2eb-47be-b47e-2f670333baa3" />

# Annotation of Canu assembly

## Prokka

<img width="455" height="161" alt="image" src="https://github.com/user-attachments/assets/7e0cdff5-42e4-49d6-9d31-dc46e1341e41" />

## Eggnog

# Synteny

# Differential expression analysis

## Pre-processing RNA-seq data

### RAW sequences QC

BH:

forward

<img width="1060" height="753" alt="image" src="https://github.com/user-attachments/assets/d67631ce-6400-40fc-8367-7f75fd539d18" />

reverse

<img width="1037" height="743" alt="image" src="https://github.com/user-attachments/assets/3cd8c040-5fa5-4675-a287-b37b7700c369" />

serum:

forward

<img width="1048" height="746" alt="image" src="https://github.com/user-attachments/assets/df9fac03-ee53-4838-9ed2-45780d5b618e" />

reverse

<img width="1053" height="738" alt="image" src="https://github.com/user-attachments/assets/2ed7ddc0-3800-44ae-b90a-2ef3cae8ec80" />

### After trimming

BH:

forward

<img width="1050" height="742" alt="image" src="https://github.com/user-attachments/assets/b1a8a1f5-5f1f-45f3-ad2d-e124afd310d2" />

reverse

<img width="1065" height="723" alt="image" src="https://github.com/user-attachments/assets/41e1729a-79c4-4048-87c1-34adf9954002" />

serum:

forward

<img width="1065" height="735" alt="image" src="https://github.com/user-attachments/assets/446e9719-59d6-4e48-8efd-6697af717edd" />

reverse

<img width="1042" height="736" alt="image" src="https://github.com/user-attachments/assets/c3371de7-9f30-4889-ad03-abc786bd7850" />

## Post mapping QC

BH

<img width="802" height="723" alt="image" src="https://github.com/user-attachments/assets/bd2a55f5-2b0d-4409-85ea-1602d1e7fefe" />

serum

<img width="801" height="727" alt="image" src="https://github.com/user-attachments/assets/1e88a550-9133-477d-a330-7e6788d9740f" />

>20 mean supposed to be good

## Count analysis

plotMA

<img width="976" height="582" alt="image" src="https://github.com/user-attachments/assets/0f7374e8-ba83-4497-afd5-1008dbe1ef6a" />

volcano plot

<img width="972" height="742" alt="image" src="https://github.com/user-attachments/assets/619c515d-d52a-4088-adeb-07920ca77d71" />

top 20 differentially expressed genes across all samples

<img width="687" height="597" alt="image" src="https://github.com/user-attachments/assets/723905a7-2f23-475f-ad7a-1cdc4e17ac6e" />

All significant differentially expressed genes

<img width="1166" height="825" alt="image" src="https://github.com/user-attachments/assets/5d65141b-2cbb-4cc0-95ed-b61dcb6c1939" />

top 10 most upregulated and top 10 most downregulated genes

<img width="1141" height="780" alt="image" src="https://github.com/user-attachments/assets/7bec92f8-9265-460d-827d-d379adc423e6" />

## COG categories for significant genes

<img width="1528" height="702" alt="image" src="https://github.com/user-attachments/assets/dc8debc4-109c-4555-90d8-714044e81dfd" />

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