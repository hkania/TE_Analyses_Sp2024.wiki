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