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

