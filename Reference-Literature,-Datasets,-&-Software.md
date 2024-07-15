# Data

## Lab Data
* The tasks at hand make use of the Yoder Lab's whole genome sequences dataset. 

* It currently includes 96 short-read assemblies and will eventually include an additional 96 short-read assemblies and 5 long-read assemblies. 

* Unmapped reads can be found on the cluster with the following path /datacommons/yoderlab/users/CAROSEG/Petriky_mistery/MALARIA/Unmapped_reads.

## NCBI Data (reference genomes)
* Link to full genome on NCBI Datasets: https://www.ncbi.nlm.nih.gov/datasets/genome/GCF_000165445.2/

* Example command of how to download one chromosome for trials. (Assumes an activated conda environment with ncbi_datasets installed)
  * `datasets download genome accession GCF_000165445.2 --chromosomes 22  --filename Mic_mur_chrom22.zip`

* Example command of how to download entire genome when ready for Earlgrey or subsequent analyses.
  * `datasets download genome accession GCF_000165445.2 --filename Mic_mur_chrom22.zip`

## Exploring the unmapped DNA and RNA reads in a songbird genome (example data)

* Paper link: https://bmcgenomics.biomedcentral.com/articles/10.1186/s12864-018-5378-2#Sec15  

* Bioproject data: https://www.ncbi.nlm.nih.gov/bioproject/208335  

* Description: This paper assembled and blasted unmapped reads to see what other biologically relevant data are in songbird sequences, including parasites. Especially relevant to my project is the Mapping and alignment of the DNA reads section. This team uses the Abyss assembler. I will consider using Megahit as an alternative assembler. 

# Unmapped Read Software
## Trimmomatic:
* Paper link: https://academic.oup.com/bioinformatics/article/30/15/2114/2390096

* Software link: https://github.com/timflutre/trimmomatic

* Description: Trimmomatic is a trimming tool for working with short-read Illumina data.

* Operating Parameters: Can be used as a package on the cluster! Requires Java 1.5+

* Licensing: GPL-3.0 license, explanation of the license [here](https://gist.github.com/kn9ts/cbe95340d29fc1aaeaa5dd5c059d2e60).

* My Plan: I will use trimmomatic to trim the unmapped reads prior to assembling with MEGAHIT.

## MEGAHIT: an ultra-fast single-node solution for large and complex metagenomics assembly via succinct de Bruijn graph 

* Paper link: https://academic.oup.com/bioinformatics/article/31/10/1674/177884    

* Software link: https://github.com/voutcn/megahit

* Description: MEGAHIT is an assembler used for metagenomics. Elise Paietta in my lab uses Megahit for identifying virus genomes. Since TEs are small and can be virus-like, this may be a good option. 

* Operating Parameters: MEGAHIT runs as a package on the cluster, and when it is called on a script you only need to provide the expected files. See [here](https://github.com/hkania/TE_Analyses_Sp2024/blob/main/unmapped_reads/megahit/scripts/megahit_P1.sh) for an example use in a sbatch script.

* Licensing: [GPL-3.0 license](https://github.com/voutcn/megahit?tab=GPL-3.0-1-ov-file#); explanation of the license [here](https://gist.github.com/kn9ts/cbe95340d29fc1aaeaa5dd5c059d2e60).

* My Plan: I will use MEGAHIT to assembly my unmapped reads into larger contigs.

## RepBase
* Link to Repbase: https://www.girinst.org/repbase/
> Need to use the account made with Duke. More curated than Dfam.

* Operating Parameters: RepBase is simply a database of consensus sequences. It can be downloaded using wget, if you have an account.

* Licensing: RepBase is proprietary, but Duke has a license to use! I have successfully uploaded the fasta and embl files for various TE analyses.

* My Plan: I will use RepBase as a library to blast against to find TEs in unmapped reads.

# Simulation Software
## RepeatModeler2 for automated genomic discovery of transposable element families 

* Paper link: https://www.pnas.org/doi/full/10.1073/pnas.1921046117  

* Data: “Scripts used for evaluating the benchmarking results are available at https://github.com/jmf422/TE_annotation/. The TE libraries produced by RepeatModeler1 and RepeatModeler2 that were used for benchmarking are available at  https://github.com/jmf422/TE_annotation/tree/master/benchmark_libraries.” 

* Description: To benchmark, the authors use well-annotated genomes and genome simulations produced using GARLIC as negative controls. 

* Operating Parameters: Repeat Modeler has many dependencies, and I am currently working to get an environment installed on the cluster to run RepearModeler. Once the dependencies and environment are ready, it should run fine in bash scripts when called on the cluster.

* Licensing: 

* My Plan: I will use simulated genomes to benchmark RepeatModeler. 

## GARLIC: Realistic artificial DNA sequences as negative controls for computational genomics 

* Paper link: https://academic.oup.com/nar/article/42/12/e99/1097867?login=true  

* Data: https://github.com/caballero/Garlic  

* Description: GARLIC is a sequence simulator that models from a given genome and removes annotated regions to provide a ‘background’ genome. One can then insert regions of interest. 
> This software generated biologically relevant data in that in mirrors the characteristics of real background genomic data.

* Operating Parameters: Requires PERL, which is already on the cluster by default. Also requires RepBase embl file. I have successfully uploaded version 1.4 to the cluster from the github installation guide. I also installed the RepBase file. The program runs fine!

* Licensing:

* My Plan: I will use GARLIC to simulate background genetic sequence to then input into an additional python script that will add in transposable elements.

## Software evaluation for de novo detection of transposons
* Paper Link: https://mobilednajournal.biomedcentral.com/articles/10.1186/s13100-022-00266-2#Sec2

* Data: https://github.com/IOB-Muenster/denovoTE-eval

* Description: This software was developed with the purpose of simulating genomic data with realistic transposable elements. It works by simulating a genome with a specified GC content and then bombarding the genome with TEs specified by the user. Intriguingly, the user can simulate TE evolutionary history via specifying percent identity, percent indels, percent fragmentation, and percent nested.
> Note, the only biological insight taken on from the simulation pipeline is the GC content.

* Operating Parameters:

* Licensing:

* My Plan:

## Dfam
* Link to Dfam: https://www.dfam.org/home
* Dfam3.8 download link: https://www.dfam.org/releases/Dfam_3.8/families/FamDB/

* Operating Parameters:

* Licensing:

* My Plan:

## RepeatMasker 

* Link to manual: https://www.animalgenome.org/bioinfo/resources/manuals/RepeatMasker.html
* Link to GitHub associated help page: https://github.com/rmhubley/RepeatMasker/blob/master/repeatmasker.help