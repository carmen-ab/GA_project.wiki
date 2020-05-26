# Genome Assembly

The first step of this project was to sucessfully run a genome assembly with Canu, since it was needed to continue with other steps. In order to do so, the following code was executed as a [batch job](https://github.com/carmen-ab/GA_project/blob/master/code/01_batch_canu.sh).

` canu \`
` -p canu -d ~/GA_project/analyses/01_assembly \`
` genomeSize=2.6m \`
` stopOnReadQuality=false \`
` corThreads=2 \`
` -pacbio-raw ~/GA_project/data/DNA/DNA_raw_data/ERR2028*.fastq.gz`

Here is the meaning of each of the options selected:
* `-p`: output prefix.
* `genomeSize`: estimated size of the genome (obtained from paper).
* `stopOnReadQuality`: as indicated in the _Student Manual_, it had to be set to false since the quality from DNA reads was not high enough for Canu to continue the assembly otherwise. 
* `maxThreads`: this option indicated the maximum number of threads (cores) that Canu can use. It was set to 2, as indicated in the _Student Manual_.