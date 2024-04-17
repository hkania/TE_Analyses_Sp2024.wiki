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
