# Genome Assembly

The first step of this project was to sucessfully run a genome assembly with Canu, since it was needed to continue with other steps. In order to do so, the following code was executed as a [batch job](https://github.com/carmen-ab/GA_project/blob/master/code/01_batch_canu.sh).

` canu \`
` -p canu -d ~/GA_project/analyses/01_assembly \`
` genomeSize=2.6m \`
` stopOnReadQuality=false \`
` corThreads=2 \`
` -pacbio-raw ~/GA_project/data/DNA/DNA_raw_data/ERR2028*.fastq.gz`

Here is the meaning of each of the options selected:
* `-p` is the output prefix.
* `genomeSize` is the estimated size of the genome (obtained from paper).
* `stopOnReadQuality`. As indicated in the _Student Manual_, it had to be set to false since the quality from DNA reads was not high enough for Canu to continue the assembly otherwise. 
* `maxThreads`. This option indicated the maximum number of threads (cores) that Canu can use. It was set to 2, as indicated in the _Student Manual_.

Once the job ended, Canu produced a large amount of output files. Some of them corresponded to contigs and unitigs. There were also folders for different logs from intermediate steps, in case information about them could be relevant to the user. One of the most relevant files was the report, which indicated that 4 contigs had been produced, in addition to other relevant information. Said contigs covered a total length of 2636043 bp. According to the paper, genome sequence had 2569357 bp. This indicates that it is likely that there are some repeats or overlaps in the produced assembly.