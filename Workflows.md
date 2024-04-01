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

## Unmapped Reads Workflow
* Packages Needed
  * Abyss (Bioconda)
  * Megahit (On cluster)
  * Earlgrey (Bioconda)
    * Need to think about Dfam versus Repbase

## Simulated Genomes Workflow