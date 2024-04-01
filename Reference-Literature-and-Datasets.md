# The tasks at hand make use of the Yoder Lab's whole genome sequences dataset. 
* It currently includes 96 short-read assemblies and will eventually include an additional 96 short-read assemblies and 5 long-read assemblies. 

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

## Dfam
* Link to Dfam: https://www.dfam.org/home

## Repbase
* Link to Repbase: https://www.girinst.org/repbase/