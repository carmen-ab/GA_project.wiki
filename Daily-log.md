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