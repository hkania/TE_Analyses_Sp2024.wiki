## General Workflows
### How to get a conda environment onto the DCC (After having set up a miniconda)
* Ask for an interactive session
  * `srun -c 2 --pty bash -i`
* Create an empty environment
  * `conda create -n ncbi_datasets`
    * Specify your environment name by replacing ncbi_datasets
* Activate and install the environment
  * `conda activate ncbi_datasets` 
  * `conda install -c conda-forge ncbi-datasets-cli`
  * Website for list of packages on bioconda and installation commands: https://bioconda.github.io/conda-package_index.html
* Print full file paths for every file in directory
`readlink -f file.txt`

## Connecting git to HPC command line
* Helpful website for pushing files: https://gist.github.com/xirixiz/b6b0c6f4917ce17a90e00f9b60566278
* Helpful website for setting up ssh key: https://chtc.cs.wisc.edu/uw-research-computing/github-remote-access
* Helpful cheatsheet of commands: https://education.github.com/git-cheat-sheet-education.pdf

### Removing a file from local (command line) and remote simultaneously
`git rm file`

`git commit -am "message"`

`git push --force -u origin main`

### Checking remote git
`git config --get remote.origin.url`

### Checking directory size
`du -h directory` This includes subdirectories

`du -sh directory` returns the size of the specified folder only

## Checking Job Attributes
`seff (JOBNUM)`

## Unmapped Reads Workflow
* Packages/Software Needed
  * Abyss (Bioconda)
  * Megahit (On cluster)
  * Earlgrey (Bioconda)
    * Need to think about Dfam versus Repbase
  * NCBI_blast+ (bioconda)

### Making Repbase database for NCBI_blast+
1. Uploaded a copy of fasta libaray from repbase to my home folder (description of files found [here](https://www.girinst.org/repbase/update/index.html).)

`wget https://www.girinst.org/server/RepBase/protected/RepBase29.03.fasta.tar.gz`

`gunzip RepBase29.03.fasta.tar.gz`

`tar xvf RepBase29.03.fasta.tar`

2. Concatenate .ref files to working folder to generate database

`cat *.ref > /cwork/hpk4/repbase.fasta`

3. In interaction session, make the ncbi database

`conda activate ncbi_blast`

`makeblastdb -in repbase.fasta -dbtype nucl -out repbase_ncbi`

* Made sure to move the resulting files into a new folder to point to when using NCBI_blast

## Simulated Genomes Workflow
* Packages/Software Needed
  * Garlic (Version 1.4 is in working condition) 
    * personal path `/datacommons/yoderlab/programs/Garlic-1.4/Garlic-1.4/`


### Below is information for accessing and running various programs for TE_benchmarking

### Commands for GARLICv1.4
* To generate a simulated genome, first we need to generate the background sequence with Garlic. 
  * The program is installed on the cluster at this path

`cd /datacommons/yoderlab/programs/Garlic-1.4/Garlic-1.4`

* To generate a new model (ie. a species to build simulated genomes from) run these commands from the path above
  * You will need to change the Org to a specific organism from [this website](http://hgdownload.cse.ucsc.edu/downloads.html) (for example, drosophila melanogaster dm3)
  * If it worked properly, you should run into no errors, and a new folder within `/datacommons/yoderlab/programs/Garlic-1.4/Garlic-1.4/data/(Org)`

`perl bin/createModel.pl -v -m (Org)`
  * See example script [here](https://github.com/hkania/TE_Analyses_Sp2024/blob/main/simulations/scripts/artificial_seq/hg38.sh)
  * Generated models can be found in `/datacommons/yoderlab/programs/Garlic-1.4/Garlic-1.4/data`

* To generate a simulated sequence from that model, run these commands (note, there is no repeat content)
  * If it worked properly, you should run into no errors and 6 new files with the output prefix should appear in `/datacommons/yoderlab/programs/Garlic-1.4/Garlic-1.4`

`perl bin/createFakeSequence.pl -m (Org) -s (size, 10000 for 10kb) -o (prefix for the output files, output_prefix) -v -N 10 --align --write_base`
  * MAKE SURE TO CHECK THE .inserts FILE DOES NOT HAVE ANYTHING IN IT
  * Flags:
    * `-v`: verbose, print the output (will go to the error file associated with the submission script)
    * `-N 10`: generate 10 sequences, each of the specified length
    * `--align`: write a file which includes the alignments of each repeat inserted into the artificial background sequence (will be used to benchmark the genomic positions of each insert to identify false positives/negatives down to individual base-pairs)
    * `--write-base`: write a file with the base fasta which includes no repeats (will be used to test the pipelines on sequences lacking repeat content)
  * See example script [here](https://github.com/hkania/TE_Analyses_Sp2024/blob/main/simulations/scripts/artificial_seq/dros6_100Mb_10.sh)
  * Generated sequences can be found in `/datacommons/yoderlab/programs/Garlic-1.4/Garlic-1.4/fake_fastas`

### Commands for SeqKit
* The generated sequences will all be in one file

### Commands for Earlgrey

`source /hpc/home/hpk4/miniconda3/etc/profile.d/conda.sh`

`conda activate earlgrey`

* When submitting a script, type `sbatch script.sh`

* For each simulated genome, you will want to submit a script using sbatch so you can let the program run while you do other things.
  * Find an example script [here](https://github.com/sierraseifert/TE_Hannah_Sierra/blob/hkania_files/earlgrey_lem_cat.sh), and edit it to match each simulated genome.
  * Alternative, you could try saving time to submit one job that will perform earlgrey on all of the genomes by writing a bash script that would submit the earlgrey script for each genome at once. There are resources online if you'd like to try this challenge!

### Commands for RepeatModeler

`cd /hpc/group/yoderlab/hpk4/repeat_modeler/RepeatModeler-2.0.3`

* For each simulated genome, you will want to submit a script using sbatch so you can let the program run while you do other things.
  * Find an example script [here](https://github.com/hkania/TE_Analyses_Sp2024/blob/main/simulations/scripts/repeat_modeler_example.sh), and edit it to match each simulated genome.
  * Alternative, you could try saving time to submit one job that will perform RepeatModeler on all of the genomes by writing a bash script that would submit the RepeatModeler script for each genome at once. There are resources online if you'd like to try this challenge!

### Commands for EDTA

`source /hpc/group/yoderlab/hpk4/miniconda3/etc/profile.d/conda.sh`

`conda activate EDTA`

* For each simulated genome, you will want to submit a script using sbatch so you can let the program run while you do other things.
  * Find an example script [here](LINK), and edit it to match each simulated genome.
    * There is no script yet!!
  * Alternative, you could try saving time to submit one job that will perform EDTA on all of the genomes by writing a bash script that would submit the EDTA script for each genome at once. There are resources online if you'd like to try this challenge!

### (Idle) Commands for .py script
* Next, we need to add in TEs of interest to the background sequence.
  * The .py script is located at this path

`cd /datacommons/yoderlab/programs/TE_simulation_software/random_sequence_TEs.py`

* You should make a new folder for each species simulation that includes all of the background sequences, fasta_list files, and repeats.fa files
  * I recommend something like this /cwork/(your netID)/simulations/add_TEs/(species)/(simulation_#)
  * Make a symbolic link to each python script in your new folder

`ln -s /datacommons/yoderlab/programs/TE_simulation_software/random_sequence_TEs.py`

`ln -s /datacommons/yoderlab/programs/TE_simulation_software/random_nest_TEs.py nest_TE.py`


* In each folder, you need to make a new config.yml, pointing to the background sequence fasta, fasta_list, and repeats.fa file within the same folder
  * These files are expected by the scripts to be in the same folder as your symbolic link
  * For the repeat files, you can go to RepBase to obtain different TE types from your organisms. RepBase is curated! It is free through Duke, and you can make your own files with those fasta sequences! 

* You must activate the conda environment to run the script

`conda deactivate`

`source /hpc/group/yoderlab/hpk4/miniconda3/etc/profile.d/conda.sh`

`conda activate TE_simulations`

* Run the script to generate a new sequence

`python andom_sequence_TEs.py`

* Run the script to generate nested TEs

`python nest_TE.py`

* Now the fasta is ready for benchmarking! It will be the file ending with _out_sequence_nest.fasta
