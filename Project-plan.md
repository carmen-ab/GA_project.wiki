# Introduction

This project is based on paper 3 for the course Genome Analysis. The aim of this project is to run the main analyses (or similar ones) from this study, from the same raw data, and try to understand how the results might differ from the original study and why do these differences occur.

The authors of this paper intended to obtain a complete genome for _Leptospirrilum ferriphilum_, and also study how different culture conditions could trigger differential expression of genes relevant to biomining. To do so, they first cultivated the samples. Afterwards, they used PacBio sequencing to obtain long reads (DNA sequencing) and assembled and annotated this genome. They also performed RNA sequencing (with an Illumina kit) and transcript analysis. Finally, proteomics data was obtained with mass spectrometry, quantified with the LFQ algorithm embedded in MaxQuant and evaluated.

# Analyses and software

During this project, the following analyses will be performed (extracted from the _Student Manual_). The ones marked as _extra_ are additional analyses, which might not be performed in case there are troubleshooting issues.

* Genome assembly of PacBio reads.
* Assembly quality assessment.
* Assembly refinement and comparison with other software (_extra_).
* Structural and functional annotation.
* Annotation refinement (verification and improvement).
* Identification of other sequences within the genome (promoters, repeats, mobile elements...) (_extra_).
* Synteny comparison with a closely related genome.
* Comparative genomics: comparison of genes in common with 1 or more species (_extra_).
* Mapping and counting RNA-seq reads, and analysis differential expression.
* Analysis of metabolism and other functional capabilities.
* Deeper analysis of the differential expression results by comparison with the results in the published paper (_extra_).

## Reads preprocessing (RNA)
For the sake of saving time, trimmed reads have been available to all of the students who are working on this project. However, it was indicated that we should still attempt to do it ourselves.
Therefore, the first step will be to use **FastQC** and **Trimmomatic** to remove any low-quality of our short RNA reads. 
* **Time this step will take**: 1h 30min (using 2 cores) 

(This time has been estimated considering the need to familiarise myself with both FastQC and Trimmomatic).

## Genome Assembly (DNA)
This step is the longest bottleneck of our study. **Canu** is a software specially indicated for long sequencing technologies, such as the ones produced with PacBio in this study. Therefore, it will be used to assemble our genome.
* **Time this step will take**: 18h (using 2 cores)

(This will be submitted as a batch job, since it is a process that requires longer running times than UPPMAX lab reservations allows to work with.)

## Assembly evaluation
In order to evaluate the assembly, both **QUAST** and **MUMmerplot** will be used. This way, I will be able to evaluate which software has produced the best assembly in comparison to the reference genome, and select the one with highest quality.
* **Time this step will take**: 30 min (using 1 core)

(The time indicated is only to run the software. It does not take into consideration the time spent comparing the results obtained. Check _Genome Visualization_ for more details.)

## Annotation

After a genome with high enough quality has been assembled, its genetic components will be assessed by annotation. For this purpose, **Prokka** and **EggNOGmapper** will be used. While **Prokka** is a pipeline that combines different tools for annotation of bacterial and other prokaryotic genomes, EggNOGmapper uses a HMM algorithm to annotate already predicted sequences. As before, this two methods will be compared based on performance.

* **Time this step will take**: 1h 45min

Prokka uses 2 cores, while EggNOGmapper will be used online.

## Mapping

**BWA** will be used to align the reads against the reference genome (or the assembly produced, if its quality is good enough) from the six different samples.
* **Time this step will take**: 7h 30min (2 cores)

(This will be submitted as a batch job, since it is a process that requires longer running times than UPPMAX lab reservations allows to work with.)

## Read counting
After the RNA reads have been mapped against the genome with BWA, a Python package called **HTSeq** will be used for counting how many of said reads map to different genomic features, like genes.
* **Time this step will take**: 12 hours

## Genome visualization
In case it is needed, **IGV** or **Artemis Comparison Tool (ACT)** will be used. These tools could be really useful to analyse genomes visually, and therefore perform annotations, genome comparisons, read mapping...
* There is not a specific set of time assigned to this task.

# Checkpoints

Analyses checkpoints have been extracted from the _Student Manual_:
* Genome assembly and annotation: **17/4**
* Comparative genomics: **29/4**
* RNA mapping: **8/5**

This makes it more reasonable to start the project by the DNA analyses, which will be indicated in the _Daily log_ page.

# Data organization

This repository (GA_project) follows the schema below:

* **DATA**. Contains three folders: metadata, DNA and RNA. The metadata folder contains a .CSV file with all the metadata information. The DNA folder contains two sub-folders, DNA_raw_data and DNA_reference. Inside each of them, soft links to the data from the project folder can be found. The RNA folder also contains two sub-folders, RNA_raw_data and RNA-trimmed, with soft links inside of them as well.
* **CODE**. All scripts for batch jobs will be found in this folder, following the structure XX_batch_program.sh.
* **ANALYSES**. This folder contains sub-folders for each 'big step' of the data analyses. Inside them, the different output files from the executed programs can be found.

A visual schema can be found in the **data_structure.txt** file.

This part of the project still remains somewhat unclear, since I have not familiarised myself yet with the different software that will be used. Therefore, in case it is needed for organization purposes (e.g., a particular program outputs a big amount of files), additional folders with the name of the particular software used will be created inside of 'analyses'.