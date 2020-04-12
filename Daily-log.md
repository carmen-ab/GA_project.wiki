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