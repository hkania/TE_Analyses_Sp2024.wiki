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

## April 17, 2024
* Ran out of space for conda environments, so set up a group miniconda.
  * This is now the base conda upon opening the terminal.
  * To change the base to personal ones, follow these commands.
  * `conda deactivate`
  * `source /hpc/home/hpk4/miniconda3/etc/profile.d/conda.sh`
  * `conda activate xxx`

## April 18, 2024
* EDTA files are located in the share folder of the EDTA environment
* Tested EDTA following the [github instructions](https://github.com/oushujun/EDTA?tab=readme-ov-file#testing)
  * Gave error with LTR retriever version 2.9.4 (known, need to update based on [this thread](https://github.com/oushujun/EDTA/issues/420))
  * Error: `Invalid value for shared scalar at /hpc/group/yoderlab/hpk4/miniconda3/envs/EDTA/share/LTR_retriever/bin/LTR.identifier.pl line 114, <ANNO> line 11.`
* Updated LTR_retriever in the conda environment to version 2.9.9 `conda update LTR_retriever` 
  * This also downgraded repeatmasker to 4.1.2
  * Superseded repeatmodler and certifi to new channels


## April 23
* `/hpc/group/yoderlab/hpk4/repeat_modeler/RepeatModeler-2.0.3/BuildDatabase -name dm3_test dm3_test_out_sequence_nest.fasta`
* Helpful page: https://bioinformaticsworkbook.org/dataAnalysis/ComparativeGenomics/RepeatModeler_RepeatMasker.html#gsc.tab=0
* Helpful page: https://darencard.net/blog/2022-07-09-genome-repeat-annotation/
* chmod change file permission so everyone can do anything

