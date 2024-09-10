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
