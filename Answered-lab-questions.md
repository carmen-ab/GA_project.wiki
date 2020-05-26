# Reads quality control

* **What is the structure of a FASTQ file?**
A FASTQ file is composed by multiple entries, each of which consists of four lines. The first one is a sequence identifier, with information about the cluster and sequencing run (instrument, run number, flowcell ID, lane, tile...). The second line contains the sequence (nucleotide bases). Afterwards, there’s a + sign that works as a separator. Finally, the last line has Illumina Quality Scores.

* **How is the quality of the data stored in the FASTQ files? How are paired reads identified?**
Data quality is stored in the quality scores, there is one character per nucleotide which indicates how likely it is that the base assigned is actually correct. Paired reads can be identified because of numbered file names. There are two files that can be found for every compressed file (*.fastqc.gz), and they are numbered. Also, they can be identified by information in their headers.

* **How is the quality of your data?**
Data quality was not optimal, for both DNA and RNA raw data. In the case of DNA, it was even necessary to indicate the software to ignore poor data quality when running the command (as stated in the Student Manual). RNA reads did improve quite a lot after trimming, which is the main reason why RNA trimmed reads were used.

* **What can generate the issues you observe in your data? Can these cause any problems during subsequent analyses?**
It is difficult to determine what caused the poor quality of the DNA data, it could have been due to experimental issues with sample preparation or processing. In the case of RNA, it could be due to the primers used or to contamination. While these problems are not enough to make our analyses unreliable, they could compromise some of our conclusions about mapping of reads to the genome or differential expression.

# Trimming / Reads preprocessing

* **How many reads have been discarded after trimming?**
Since we counted with the reads trimmed by the original authors, I decided to only perform the trimming analysis as a demonstration to how that step would be performed. Therefore, only one sample was analysed (ERR2036629). Most of the reads were kept after trimming, only ~12% was discarded. This information was obtained from the Slurm output file, a segment of which is copypasted below.
Input Read Pairs: 24278349 Both Surviving: 21473147 (88.45%) Forward Only Surviving: 2662184 (10.97%) Reverse Only Surviving: 91266 (0.38%) Dropped: 51752 (0.21%) 

* **How can this affect your future analyses and results?**
Since not too many reads were removed, trimming poor quality reads should improve the reliability of this analysis. Mapping of the reads and expression analyses should improve as a consequence of trimming.
How is the quality of your data after trimming?
In most of the samples, trimming actually does not affect our results that much, since quality seems to be high enough. However, there are some of them with very poor quality. When trimming, all of these poor quality reads had good enough quality, according to FastQC’s reports.
(This question was answered using trimmed reads from authors, since I only trimmed one sample myself).

* **What do the LEADING, TRAILING and SLIDINGWINDOW options do?**
The LEADING option compares the start of a read with a user-defined minimum quality score. If it is below the threshold, a number of bases (set by user) will be removed. TRAILING does the same at the end of the read. SLIDINGWINDOW, as its name suggests, passes a dynamic panel of a particular length through the read, and trims whatever is below the quality requirements.

# Genome Assembly

* **What information can you get from the plots and reports given by the assembler (if you get any)?**
Canu is an assembler that provides a lot of information to the user, both in the form of plots and reports. In its report, it informs the user of how many reads were corrected and trimmed, the amount of contigs and unitigs found and several quality characteristics of them. For example, 4 contigs were produced, no bubbles were found and 3946 sequences were unassembled. Plots for both contigs and unitigs are also generated.

* **What intermediate steps generate informative output about the assembly?**
Canu generates a lot of information about the intermediate steps it performs. Its output produces, for example, a correction and trimming folder with logs about corrected reads. It also generates a folder, called canu-logs, with information about steps performed by this assembler.

* **How many contigs do you expect? How many do you obtain?**
The amount of contigs obtained was expected to be somewhat variable. As Max, one of the teaching assistants of this course, explained in Slack, the assembly is a heuristic process and does not always produce the same output. The authors of the paper obtained two of them, while Canu produced four in my case. This was to be expected.

* **What is the difference between a ‘contig’ and a ‘unitig’?**
A unitig is a verified, or high-confidence contig. Contigs are sets of reads that are put together to cover a continuous, contiguous sequence. Unitigs are an unique assembly of a subset of fragments, there are no other possible choices for how that region could be assembled (ignoring the existence of repeats).

* **What is the difference between a ‘contig’ and a ‘scaffold’?**
A scaffold is a combination of ordered contigs that are connected together, a set that can also include gaps between said contigs. Contigs are, by definition, continuous. 

* **What are the k-mers? What k-mer(s) should you use? What are the problems and benefits of choosing a small kmer? And a big k-mer?**
A k-mer is a subset of a sequence, of an assigned length k. According to Canu’s documentation, it is ‘a contiguous sequence of k bases’. Choosing a k-mer depends on the particularities of your data and what information you intend to obtain. Using a big k-mer makes it less likely to generate the exact same k-mer twice, so similar regions like repeats will be better assembled. In the other hand, it also makes it more vulnerable to sequencing errors. Small k-mers are a good idea for analysis of short reads or if there are not many repeats. It is also less computationally expensive.

* **Some assemblers can include a read-correction step before doing the assembly. What is this step doing?**
Canu is one of those assemblers. Its read-correction step consists on a quality assessment of the reads. If any segments are considered to have too poor quality to be assembled, they are trimmed from the reads. This is extremely convenient for the user, since they do not have to perform quality evaluations of the raw data before assembling.

* **How different do different assemblers perform for the same data?**
Only Canu was used for assembly in my analysis. According to the paper, authors used HGAP3 at their sequencing facility, and afterwards they used Gepard to inspect dot plots and Circlator to circularize it. Since I have not performed those steps, I cannot really make an informed comparison.

* **Can you see any other letter apart from AGTC in your assembly? If so, what are those?**
There are no other letters apart from AGTC in my assembly. For example, a possibility would have been N (any nucleotide) or W (indicating A or T, ‘weak’ nucleotides because of their two hydrogen bonds).

# Assembly evaluation

* **What do measures like N50, N90, etc. mean? How can they help you evaluate the quality of your assembly? Which measure is the best to summarize the quality of the assembly (N50, number of ORFs, completeness, total size, longest contig ...)**
NX measurements are quality parameters that give you the length of the shortest contig needed to cover X% of the genome. They are frequently used to evaluate assembly quality (especially N50) since high values would indicate that there is a long average length of contigs. However, what is considered a ‘high’ value depends of the particular case that is under study. Therefore, this parameter should not be used to compare different assemblies (of different genomes) in many cases. Assessing assembly quality can be tricky, and therefore, it is most useful to take into account different parameters and use reference literature of similar organisms.

* **How does your assembly compare with the reference assembly? What can have caused the differences?**
While reading Quast’s report, it was brought to my attention that my assembly contained one misassembly of a very large size (2563357 bp), which was the same as the size of the largest contig. However, other parameters seem to be fine, so it was unlikely that any big mistakes were committed during the assembly. While this can seem confusing at first, it is most likely a consequence of this genome being circular.

* **Why do you think your assembly is better/worse than the public one?**
I do not think that there are extremely significant differences between my assembly and the public one. Most of Quast’s plots show a good overlap between this assembly and the reference. The output from nucmer does not show any big issues either. However, it is true that this assembly could have been improved if I had more expertise.
