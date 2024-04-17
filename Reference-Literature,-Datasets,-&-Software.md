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

## Exploring the unmapped DNA and RNA reads in a songbird genome 

* Paper link: https://bmcgenomics.biomedcentral.com/articles/10.1186/s12864-018-5378-2#Sec15  

* Bioproject data: https://www.ncbi.nlm.nih.gov/bioproject/208335  

* Description: This paper assembled and blasted unmapped reads to see what other biologically relevant data are in songbird sequences, including parasites. Especially relevant to my project is the Mapping and alignment of the DNA reads section. This team uses the Abyss assembler. I will consider using Megahit as an alternative assembler. 

## MEGAHIT: an ultra-fast single-node solution for large and complex metagenomics assembly via succinct de Bruijn graph 

* Paper link: https://academic.oup.com/bioinformatics/article/31/10/1674/177884    

* Description: Megahit is an assembler used for metagenomics. Elise Paietta in my lab uses Megahit for identifying virus genomes. Since TEs are small and can be virus-like, this may be a good option. 

## RepeatModeler2 for automated genomic discovery of transposable element families 

* Paper link: https://www.pnas.org/doi/full/10.1073/pnas.1921046117  

* Data: “Scripts used for evaluating the benchmarking results are available at https://github.com/jmf422/TE_annotation/. The TE libraries produced by RepeatModeler1 and RepeatModeler2 that were used for benchmarking are available at  https://github.com/jmf422/TE_annotation/tree/master/benchmark_libraries.” 

* Description: To benchmark, the authors use well-annotated genomes and genome simulations produced using GARLIC as negative controls. 

## Realistic artificial DNA sequences as negative controls for computational genomics 

* Paper link: https://academic.oup.com/nar/article/42/12/e99/1097867?login=true  

* Data: https://github.com/caballero/Garlic  

* Description: GARLIC is a sequence simulator that models from a given genome and removes annotated regions to provide a ‘background’ genome. One can then insert regions of interest. 
> This software generated biologically relevant data in that in mirrors the characteristics of real background genomic data.

## Software evaluation for de novo detection of transposons
* Paper Link: https://mobilednajournal.biomedcentral.com/articles/10.1186/s13100-022-00266-2#Sec2

* Data: https://github.com/IOB-Muenster/denovoTE-eval

* Description: This software was developed with the purpose of simulating genomic data with realistic transposable elements. It works by simulating a genome with a specified GC content and then bombarding the genome with TEs specified by the user. Intriguingly, the user can simulate TE evolutionary history via specifying percent identity, percent indels, percent fragmentation, and percent nested.
> Note, the only biological insight taken on from the simulation pipeline is the GC content.

## Dfam
* Link to Dfam: https://www.dfam.org/home

## Repbase
* Link to Repbase: https://www.girinst.org/repbase/
> Need to use the account made with Duke. More curated than Dfam.