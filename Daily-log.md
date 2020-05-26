# 11/04/2020

During last Friday's lab session, several attempts to run a genome assembly with Canu were made. However, there were many mistakes due to a bad organization. For example, I did not create a copy of the repository in UPPMAX, or saved and examined my metadata properly before starting my analyses.
For this reason, I had to reconsider many aspects of my project and almost start from scratch, but with more knowledge and patience. These was the work done, in chronological order:

1. Deleted previous folders from UPPMAX (using "rm -r" or "rmdir", according to what was needed).
2. Created copy of repository in UPPMAX.
3. Created data_structure document and wrote a representative diagram of my organization in it.
4. Created a data folder and subsequent sub-folders. Added folder with metadata file (downloaded according to instructions from the _Student Manual_ and after examining it).
5. Created code folder and 01_assembly as a sub-folder. Wrote script for batch job in Canu (for the genome assembly). Several updates with new attempts to run the program.

To do for next session:
* Run Canu correctly and obtain results.
* Run FASTQ and Trimmomatic on RNA raw reads.


# 12/04/2020

During this session:

1. Canu was run again, this time with no immediate error message afterwards.
Apparently, the main issues were that the path to the files/directory was written incorrectly and that in Canu 2.0, stopOnReadQuality is not an existent parameter. For this reason, Canu 1.8 was chosen instead. Since Canu takes a long time to run, I continued to work on the RNA data.

2. Updated data structure file and project plan. Slight changes were made on the data_structure.txt file. The section on data organization had not been updated to include yesterday's changes, so it was updated accordingly. Other minor typos were also fixed.

3. Documented myself about how FASTQ and Trimmomatic work. Reading tutorials and help pages in detail will avoid myself losing lots of time and committing avoidable mistakes, as it happened when running Canu yesterday.

4. Ran FASTQC on the terminal. I also added a new file, called commands.txt, to my code folder. In said file, I will include all commands that are not run as batch jobs and that are not already included in the _Student Manual_.

5. While executing the former step, the pipe broke. Therefore, I chose instead that it would be a safer route to run FASTQC as a batch job. A new script file was created and commands.txt was modified accordingly.

To-dos for next session:
* Run Trimmomatic.
* Check out Canu output.
* Read on Quast and MUMmerplot. If possible, run them as well.

# 15/04/2020

During this scheduled lab session:

1. Revised Canu output. Everything seemed to be correct, I obtained 4 different contigs from my assembly. This number seemed to be within the expected range, according to one of the TAs. I explored the different files.
2. Created slurm folder for reports. It has been added to the code folder.
3. Read the tutorial on Quast and ran it from the terminal. Output files were stored in a new folder, called 02_quast, inside 01_assembly. Rearranged the 01_assembly so that it now contains a new 01_canu folder, inside of which are the output files produced by Canu. The code used was saved in the commands.txt file.
4. Tried to upload the files produced by Canu and Quast, but made a mistake while comitting. I spent a lot of time trying to unstage files and un-do commits, quite unsuccessfully. I was unable to upload any new files to GitHub.

To-dos for next session:

* Fix issue with repository.
* Update data structure file.
* Run MUMmerplot.
* Read on Prokka and eggNOGmapper for the annotation step. If possible, run them as well.

# 16/04/2020

During this session:

1. I tried to fix the problem with the repository by executing a hard reset without fully understanding the concept. This lead to a lot of files being lost. Just for the sake of safety and being able to meet deadlines, I submitted a new batch job for a Canu assembly and created a new folder, called 01_canu_2, while I tried to recover my old files.

2. I read a lot on Git commands, how to properly reset and how to recover old versions of the repository. I was able to recover the data from my analyses folder using [this guide](http://www.programblings.com/2008/06/07/the-illustrated-guide-to-recovering-lost-commits-with-git/) and [also this guide](https://devconnected.com/how-to-undo-last-git-commit/). Even if it meant spending some time, it ended up meaning I wouldn't have to wait for a Canu assembly to run so late into the course. I sucessfully updated the repository and pushed my commits without any further issues.

3. I wanted to run MUMmerplot to compare that output to what I obtained with Quast. However, I realised that I did not fully understand Quast's report or how to proceed. From my report, I could gather that I had one contig out of four that was very long, 2563357 bps long, while the reference genome is 2610531 bps. The total length assembled is 2636043 bps. This seems to indicate that there are some contigs covering the same region of the genome. Also, I get one hit from one misassembly. According to the files from the contigs_report folder, it seems to be due to one very significant rellocation. I should probably be able to edit my assembly somehow and get rid of not-useful contigs, but it is something I am struggling with. 

To-dos for next session:

* Update data structure file.
* Ask TA about Quast output and MUMmerplot.
* Run MUMmerplot.
* Read on Prokka and eggNOGmapper for the annotation step. If possible, run them as well.

# 17/04/2020

Before the scheduled session with the TAs:

1. I moved the Slurm report from the new assembly to my Slurm folder. I also finally updated the data structure file. 
2. After reading the Prokka documentation, I started to work on the batch job. However, I had some doubts regarding the --proteins option. Considering this in additing to my questions about the Quast output, I decided it would be best to wait until the session with the TA before continuing to work on the project.

To-dos for next session:

* Solve questions about assembly and annotation.
* Re-evaluate how to continue working on the project and consider next steps.

# 08/05/2020

Since I have not been able to register daily logs of my progress for some time, I have decided instead to provide a short summary of what has changed so far. I apologize for the inconvenience. Current state of the project:

1. Prokka was run succesfully, thanks to the indications from the TA from last scheduled session. More genes were found than in the paper, which was to be expected due to the time gap between analyses (databases would be more updated now, in 2020, than in 2017). In order to try to obtain even more information, I also used the online version of eggNOGmapper to annotate the genome. This is currently running.
2. The FastQC output seems quite difficult to understand, since it produces many files for the same samples, making comparison with trimmed reads a not-immediate task. I plan on asking the TA about this during today's scheduled lab session.
3. I have been looking forward to perform the homology/synteny comparison analysis. As it was stated in the paper, there are some known organisms in the _Leptospirillum_ genus, such as _L. ferrooxidans_ or _L. rubarum_. I have been able to download the complete genome from _L. ferrooxidans_. However, I also wanted to perform an extra analysis with information from _L. rubarum_. I do not seem to find any good genomes from this organism.
4. I would like to ask the TA some questions about using Artemis or IGV for figures.

Lab session with the TA:
1. Question about FastQC was solved. He gave me some solution to try once UPPMAX is back, so I can obtain one single FastQC plot that is easier to look at and analyse.
2. Question about _L. rubarum_ was solved. There are no 100% complete _L. rubarum_ assemblies available. Therefore, I will only perform the synteny comparison with _L. ferroxidans_ once UPPMAX is back.
3. Questions about ACT were also solved.

To be done:
* Run BWA batch job.
* Download ACT to generate figures.
* Run BLAST for homology analysis.

# 11/05/2020

UPPMAX has not been available for a few days, and continues not to be by today's lab session. I have not been able to work in the project for some time as a consequence of this issue.

# 14/05/2020

During today's lab session:
1. With instructions from the TA, I ran a new FastQC batch job to generate only one file, as established in previous log.
2. I looked into downloading ACT viewer. This proved to be a more complicated task than I expected. Bioconda installation failed. I am looking into approaches for installation within WSL.

To do:
* Install ACT.
* Read FastQC output.
* Run BWA job.

# 18/05/2020

During today:
1. I finally managed to install ACT locally on my computer. This is something I would have wished to have put more energy into while UPPMAX was down, but I did not expect it to be so problematic. However, I finally succeeded.
2. Created .gitignore file for better management ad updated files in GitHub.
3. For some reason, my FastQC and BLAST jobs kept on failing. I decided to re-run FastQC for a last time, but give this task less of a priority.

To do:
* Run BLAST succesfully (required for ACT).
* Generate synteny plots with ACT viewer.
* Run BWA batch job.

# 20/05/2020

During today's lab session:
1. I finally managed to run my BLAST job succesfully. I found out that I had been using the wrong prokka file to perform this task, which was making it impossible to perform correctly. I executed the program with prokka_.fna, without any annotation information. This file was renamed and put into a new folder (04_synteny) inside analyses, to make everything easier to find.
2. With the BLAST output, I used ACT viewer to generate synteny files. _L. ferriphilum_ and _L. ferrooxidans_ seem to be quite similar in regards to genomic content, but there has been a lot of shuffling regarding positions in the genome.
3. BWA needs to generate a database with the index command before any mapping can be executed. I had quite similar issues as those with the BLAST job, since I kept using the wrong files from Prokka to generate it. I finally obtained a good database to use.
4. FastQC seems to have failed again. Therefore, I decided to ignore this secondary task for now, and revisit it later if I have time to do so in the future.
5. I ran BWA mem, as recommended in the guide, and combined it with samtools in order to generate .bam files, instead of the very heavy .sam files. I was, however, not very content with how I wrote this code, since I used a lot of repetition and could have probably done it with a loop. Since I am not very experimented with Bash and do not have lots of time either, I decided to look into it if I was to need it in the future.

To do:
* Write HTSeq job and run it.
* Analyse obtained data with DESeq2 package in R.

# 22/05/2020

During today's session:
1. I read the Slurm job output for BWA. I found it slightly concerning, since it kept mentioning 'skip orientation RR as there are no enough pairs'. After some research online, I found this to be expected and not an indication of any issues with BWA.
2. I read the HTSeq documentation, in order to understand how to use it. I also looked into how to write loops in Bash, since I realised I would otherwise write almost identical lines of code again. In this case, it would be very easy to commit typos, so I found it somewhat relevant. After some trial and error, I managed to write my script succesfully. Before running HTSeq, I generated a new file from the prokka_.gff, removing all nucleotide sequences from it.

To do:
* Read HTSeq Slurm job output and files.
* Analyse obtained data with DESeq2 package in R.

# 23/05/2020

During today's session:
1. I read the DESeq2 documentation onto how to analyse counts from .bam files. While explained in a lot of detail, which was tremendously useful, I also found it somewhat confusing. I needed to look into [additional documentation](https://lashlock.github.io/compbio/R_presentation.html) in order to be able to use the DESeq2 package successfully. I managed to perform a statistical analysis and obtained a relevant PCA plot.
2. Looking at the required questions and answers from the Student Manual, I realised I was lacking on information from Trimmomatic and FastQC. I had let these steps as something secondary to look into later, since I had issues performing them and more time-consuming tasks ahead of me. Therefore, I started to read into documentation to figure out what my initial issues with FastQC were and how to use Trimmomatic properly.

To do:
* Run Trimmomatic and FastQC.
* Update GitHub with everything required before deadline.

# 24/05/2020 - 26/05/2020

During last days before deadline:
1. Trying to run FastQC to generate only one file was still not working. Therefore, instead I decided to use MultiQC, a tool which would allow me to see all of the information I had already generated in one folder, but arranged together in an easy-to-visualize way. It would have been good to know about this tool beforehand.
2. I managed to run Trimmomatic succesfully. Since I had performed my analyses with the trimmed reads from the authors, I decided it was most reasonable to perform this step in only one of the files, as a proof-of-concept. In order to do so, I used the Trimmomatic manual and details from the paper, such as the adapter used.
3. In addition, I ran eggNOGmapper to have more insight into the annotation of my genome, and also to facilitate differential analyses steps in RStudio. This had some trial and error, since I accidentally chose the wrong files from Prokka a couple of times.
4. Prepared all figures to upload and polished answers to different questions. I made sure all relevant files were uploaded to GitHub and information was properly updated.