Below is the final project overview for Hannah Kania, BIO724D_Spring2024.

Expandable **Details** sections include relevant information verbatim from associated links. 
* For example, the **Details** arrow within the Background & Challenge section includes the paragraphs from the Repository README linked directly above.
 
## Background & Challenge
See Repository [README.md](https://github.com/hkania/TE_Analyses_Sp2024/blob/main/README.md) 

<details>
  <summary>Details</summary>

### Background
Transposable elements (TEs) are selfish genetic units that amplify their own replication within the genome of a host. Some refer to TEs as parasitic due to the nature of their propagation. TEs have been implicated in driving evolutionary patterns from genetic novelty, including placentas in mammals, to reproductive isolation, such as driving incompatibilities between closely related Drosophila species. Much of what is collectively understood about TEs comes from empirical studies in model organisms. However, there is a dearth of knowledge concerning the role of TEs in wild systems, especially as they relate to the process of speciation. I will investigate the putative role(s) of TEs in the speciation process of mouse lemurs, which are thought to have radiated into tens of species in the last 1.5 million years. I will start by identifying TEs within my study genomes. 

De novo modeling pipelines for identifying TEs in genomes include well known RepeatModeler and EDTA. I will use EarlGrey, a newly developed pipeline that takes advantage of RepeatModeler and adds additional steps to return further curated TE sequences. Importantly, a comprehensive benchmarking paper for de novo TE annotation pipelines has not been established. This can make it tricky to decide which software to use when working with new genomes. 

**Consequently, there are two relevant challenges I will address in my final project for Biology 724D Spring 2024.** 
  * Update: As of April 15, 2024 only the first aim will be addressed as part of the final project. Aim two will be addressed separately. It is still contained here for Hannah's organization.

### Aims
First, I aim to blast the unmapped reads from whole genome short read sequences against the Dfam or Rebpase databases and/or send them through a TE annotation pipeline. 
* Dfam is an open-access database including over 25,000 curated TE families from more than 2,000 species. Repbase is another popular option, albeit proprietary, with over 80,000 TE families from more than 1,600 species.
* I have short-read genome assemblies from 96 mouse lemurs that were mapped to the current Microcebus murinus reference genome. If any of the sequences belong to a non-murinus individual, or if a murinus individual has a TE that is not identified in the current reference genome, due to different evolutionary histories, then TEs that are not specific to murinus may be present in unmapped reads.  

</details>

## Data Sets
See [Reference Literature, Datasets, & Software](https://github.com/hkania/TE_Analyses_Sp2024/wiki/Reference-Literature,-Datasets,-&-Software)

<details>
  <summary>Details</summary>

### Lab Data
* The tasks at hand make use of the Yoder Lab's whole genome sequences dataset. 

* It currently includes 96 short-read assemblies and will eventually include an additional 96 short-read assemblies and 5 long-read assemblies. 

* Unmapped reads can be found on the cluster with the following path /datacommons/yoderlab/users/CAROSEG/Petriky_mistery/MALARIA/Unmapped_reads.

### NCBI Data (reference genomes)
* Link to full genome on NCBI Datasets: https://www.ncbi.nlm.nih.gov/datasets/genome/GCF_000165445.2/

* Example command of how to download one chromosome for trials. (Assumes an activated conda environment with ncbi_datasets installed)
  * `datasets download genome accession GCF_000165445.2 --chromosomes 22  --filename Mic_mur_chrom22.zip`

* Example command of how to download entire genome when ready for Earlgrey or subsequent analyses.
  * `datasets download genome accession GCF_000165445.2 --filename Mic_mur_chrom22.zip`

### Exploring the unmapped DNA and RNA reads in a songbird genome 

* Paper link: https://bmcgenomics.biomedcentral.com/articles/10.1186/s12864-018-5378-2#Sec15  

* Bioproject data: https://www.ncbi.nlm.nih.gov/bioproject/208335  

* Description: This paper assembled and blasted unmapped reads to see what other biologically relevant data are in songbird sequences, including parasites. Especially relevant to my project is the Mapping and alignment of the DNA reads section. This team uses the Abyss assembler. I will consider using Megahit as an alternative assembler. 

</details>

## Data formats
Descriptions of the unmapped_reads data and file organizational structure are provided in this [README.md](https://github.com/hkania/TE_Analyses_Sp2024/blob/main/unmapped_reads/README.md)
### Data:
The raw data is held within fasta.gz and bam files. These files include sequencing information about paired-end reads. These files are manipulated throughout my workflow, producing temporary trimmed unassembled read fasta files and intermediate contig fasta files. The pipeline generates final data as full assembly fastas and repeat blast results.
* See [/unmapped_reads/abyss_unmapped/fasta](https://github.com/hkania/TE_Analyses_Sp2024/tree/main/unmapped_reads/abyss_unmapped/fasta) directory for an example of one sample's raw zipped fastas and bam file.
* See [/example_data/P1_S17_SE_assembly](https://github.com/hkania/TE_Analyses_Sp2024/tree/main/unmapped_reads/example_data/P1_S17_SE_assembly) for examples of pipeline outputs.
### Metadata:
General metadata can be found in an overview file which contains information about each sample: ID, location, species, sampling trip, location collected, related question in the larger lab project, and sample group. Importantly, location and sample group will inform downstream analyses.
* See [/unmapped_reads/historical_hybrids_metadata.csv](https://github.com/hkania/TE_Analyses_Sp2024/blob/main/unmapped_reads/historical_hybrids_metadata.csv)

Metadata associated with the scripts used are held within folders for each step. These metadata specifically inform on file paths and sample names.
* See [/unmapped_reads/megahit/metadata](https://github.com/hkania/TE_Analyses_Sp2024/tree/main/unmapped_reads/megahit/metadata) for metadata associated with running my trimmomatic and megahit scripts.
* See [/unmapped_reads/TE_blast/metadata](https://github.com/hkania/TE_Analyses_Sp2024/tree/main/unmapped_reads/TE_blast/metadata) for metadata associated with running my blastn+ script.

Data formats and metadata -- what standard data formats are relevant to your workflow? What types of metadata will be important to incorporate into your analyses?

## Software
See [Reference Literature, Datasets, & Software](https://github.com/hkania/TE_Analyses_Sp2024/wiki/Reference-Literature,-Datasets,-&-Software)

<details>
  <summary>Details</summary>

## Unmapped Read Software
### Trimmomatic:
* Paper link: https://academic.oup.com/bioinformatics/article/30/15/2114/2390096

* Software link: https://github.com/timflutre/trimmomatic

* Description: Trimmomatic is a trimming tool for working with short-read Illumina data.

* Operating Parameters: Can be used as a package on the cluster! Requires Java 1.5+

* Licensing: GPL-3.0 license, explanation of the license [here](https://gist.github.com/kn9ts/cbe95340d29fc1aaeaa5dd5c059d2e60).

* My Plan: I will use trimmomatic to trim the unmapped reads prior to assembling with MEGAHIT.

### MEGAHIT: an ultra-fast single-node solution for large and complex metagenomics assembly via succinct de Bruijn graph 

* Paper link: https://academic.oup.com/bioinformatics/article/31/10/1674/177884    

* Software link: https://github.com/voutcn/megahit

* Description: MEGAHIT is an assembler used for metagenomics. Elise Paietta in my lab uses Megahit for identifying virus genomes. Since TEs are small and can be virus-like, this may be a good option. 

* Operating Parameters: MEGAHIT runs as a package on the cluster, and when it is called on a script you only need to provide the expected files. See [here](https://github.com/hkania/TE_Analyses_Sp2024/blob/main/unmapped_reads/megahit/scripts/megahit_P1.sh) for an example use in a sbatch script.

* Licensing: [GPL-3.0 license](https://github.com/voutcn/megahit?tab=GPL-3.0-1-ov-file#); explanation of the license [here](https://gist.github.com/kn9ts/cbe95340d29fc1aaeaa5dd5c059d2e60).

* My Plan: I will use MEGAHIT to assembly my unmapped reads into larger contigs. 

### RepBase
* Link to Repbase: https://www.girinst.org/repbase/
> Need to use the account made with Duke. More curated than Dfam.

* Operating Parameters: RepBase is simply a database of consensus sequences. It can be downloaded using wget, if you have an account.

* Licensing: RepBase is proprietary, but Duke has a license to use! I have successfully uploaded the fasta and embl files for various TE analyses.

* My Plan: I will use RepBase as a library to blast against to find TEs in unmapped reads.
</details>

## Computing Needs
Computing needs -- What are your estimates of requirements of disk space, memory, CPU time? Can it run on a laptop? Can it run on a workstation in your lab? Does it need to run on a cluster? Does it need GPUs?

## Workflow Organization & Reproducibility

* For this project, I organized a [GitHub repository](https://github.com/hkania/TE_Analyses_Sp2024) to store important scripts and text files as well as example inputs and outputs. 

  * The [unmapped_reads directory](https://github.com/hkania/TE_Analyses_Sp2024/tree/main/unmapped_reads) contains all subdirectories associated with the project. There is a subdirectory for each pipeline used - TE_blast, abyss_unmapped, and megahit - as well as a subdirectory containing example data and outputs. There is a metadata file as well. 
    * See [unmapped_reads/README.md](https://github.com/hkania/TE_Analyses_Sp2024/blob/main/unmapped_reads/README.md) for a longer description of the organizational structure within each subdirectory. This file will help with reproducibility when I run the analyses in the future, and for other users to easily follow along.

* The [repository wiki](https://github.com/hkania/TE_Analyses_Sp2024/wiki) includes a [Workflows page](https://github.com/hkania/TE_Analyses_Sp2024/wiki/Workflows) that outlines procedures for running the associated scripts and descriptions about the importance of each step.
  * The page includes [general workflows](https://github.com/hkania/TE_Analyses_Sp2024/wiki/Workflows#general-workflows) full of helpful tips and tricks to make working on the cluster easier in the future. 
* Another page, [Trial Notes](https://github.com/hkania/TE_Analyses_Sp2024/wiki/Trial-Notes) keeps track of my progress, decisions, and potential reversions as I work through different pipelines.

* Backups: I plan to use the GitHub repository to upload files as they change. This will allow for version control as well as back-ups in case something goes wrong. So, I effectively have a copy of everything on the cluster and a copy on GitHub. The raw data is backed-up every 2 weeks on the cluster, as it it housed in our lab directory.

* Sharing: I intend to share this repository with the lab once I complete the analyses. Associated files are annotated well with comments to help users in the future. All details associated with this repository will be shared upon publication, and/or moved to another platform that the publication uses.

## Branching Points
Branch points and decision points -- will you have branch points or decision points in your workflow? What sort of data validation is necessary at key steps in your workflow? Are the outputs at intermediate steps likely to have a major impact on follow-up experiments or determining whether you'll pursue the project further?

## Visualizations
Visualization -- What sort of plots and figures do you anticipate making? Are these easily accomplished in R and/or Python? Will you need to generate new types of figures or data representations?

## Statistics
Statistical and computational concepts you'll need to understand to interpret the results -- How will you know if your results make sense? What are your gut checks? What sort of standards and controls will you employ to evaluate not only the quality of data but also correctness of results? Do you plan to do any statistical modeling? Machine learning? Do you currently have the statistical expertise you anticipate you'll need?