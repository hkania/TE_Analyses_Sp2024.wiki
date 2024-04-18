## Here are notes from trials of the analyses Hannah will perform in Spring 2024.

# Unmapped Reads

## April 8, 2024
* Built a database with repeats from Repbase to blast the assemblies against (see workflow [here](https://github.com/hkania/TE_Analyses_Sp2024/wiki/Workflows#general-workflows).)
* For Petricky1 in /work/hpk4/megahit/petriky1/P1_S17_SE_assembly/final.contigs.fa

`blastn -query /cwork/hpk4/megahit/petriky1/P1_S17_SE_assembly/final.contigs.fa -db repbase_ncbi -out ../petriky1_blastn.txt -outfmt 6`
  * outfmt 6 flag provides a readable format with hits
    * Query ID, subject ID, % identity, alignment length, mismatches, gap openings, query start, query end, subject start, subject end, e-value, bit score 
  *  **VERY IMPORTANT THAT YOU RUN THIS IN THE SAME FOLDER AS THE DATABASE OR POINT CORRECTLY!!!!!!!!!**
  * Used [this website](https://conmeehan.github.io/blast+tutorial.html) for help.

* After running Abyss, looked for all final contigs in the assembly folder using this command. 

`find . -type f -name "final.contigs.fa"`
  * Then, I copied and edited in BBEdit to add in full path names in order to generate a .txt file for a slurm array to run NCBI_blast on 10 genomes imultaneously.



# Genome Simulations

## April 2, 2024
* For the .py script (https://github.com/IOB-Muenster/denovoTE-eval/blob/main/random_sequence_TEs.py) lines 52-61 are where to specify the 'random sequence.' The challenge will be to remove this random generation and simply input the TEs.

## April 11, 2024
* Added Garlic software to the cluster
  * Path `/datacommons/yoderlab/programs/Garlic-1.4/Garlic-1.4`
* May need to replace Repbase EMBL with the one configured for RepeatMasker, currently is regual EMBL
  * If this is the case, will need to edit the createFakeSequence.pl script in bin

## April 17, 2024
* Ran out of space for conda environments, so set up a group miniconda.
  * This is now the base conda upon opening the terminal.
  * To change the base to personal ones, follow these commands.
  * `conda deactivate`
  * `source /hpc/home/hpk4/miniconda3/etc/profile.d/conda.sh`
  * `conda activate xxx`