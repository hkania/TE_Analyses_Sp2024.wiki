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

## May 29, 2024
### Attempted to build a model using a newer drosophila genome from UCSC
#### Attempt 1
* used these commands to upload the corresponding files and to run the Garlic script to generate the model:

  * from `/cwork/hpk4/genome_UCSC_test/dm6`: 
    * `wget [file]`
    * Files are: https://hgdownload.soe.ucsc.edu/goldenPath/dm6/bigZips/(xxx)
      * dm6.fa.out.gz, dm6.trf.bed.gz, dm6.fa.out.gz (not the right one!), & /genes/dm6.ensGene.gtf.gz

  * from `/datacommons/yoderlab/programs/Garlic-1.4/Garlic-1.4/`: 
    * `perl bin/createModel.pl -v -m dros6 -f /cwork/hpk4/genome_UCSC_test/dm6/dm6.fa -r /cwork/hpk4/genome_UCSC_test/dm6/dm6.fa.out -t /cwork/hpk4/genome_UCSC_test/dm6/dm6.trf.bed -g /cwork/hpk4/genome_UCSC_test/dm6/dm6.ensGene.gtf`

* returned errors: `Argument "LINE/R1" isn't numeric in subtraction (-) at bin/createModel.pl line 927.`
* Found that the newer repeat masker files are not alignment files like the ones used by the program. 

#### Attempt 2
* Located the correct file at https://www.repeatmasker.org/species/dm.html
  * URL: https://www.repeatmasker.org/genomes/dm6/RepeatMasker-rm406-dfam2.0/dm6.fa.align.gz
* Attempted to build the model again using this command in `/datacommons/yoderlab/programs/Garlic-1.4/Garlic-1.4/`
  * `perl bin/createModel.pl -v -m dros6 -f /cwork/hpk4/genome_UCSC_test/dm6/dm6.fa -r /cwork/hpk4/genome_UCSC_test/dm6/dm6.fa.align -t /cwork/hpk4/genome_UCSC_test/dm6/dm6.trf.bed -g /cwork/hpk4/genome_UCSC_test/dm6/dm6.ensGene.gtf`

* **THIS WORKED!**

## June 1, 2024
* Started on adding additional models to Garlic
  * hg38 (human)
    * Process killed --> interactive session ran out of memory
    * ` analyzing sequence chr3_KI270777v1_alt
    analyzing sequence chr14_KI270845v1_alt
    analyzing sequence chr14_KI270724v1_random
    analyzing sequence chr17_KI270908v1_alt
    analyzing sequence chrUn_KI270393v1
writing k-mer profile in "hum38.kmer.K4.W1000.data"
writing GC transitions in "hum38.GCt.W1000.data"
Creating the repeats table
profiling repeats
reading coordinates for genes
  parsing TRF files
  Profiled 377095 simple repeats
  parsing RepeatMasker align file
Killed
`
    * Finished model using sbatch on perl command, now ready to go! In /data as `hum38`
  * myoluc2 (microbat) --> uploaded necessary files

## June 18, 2024
* After reading benchmarking papers, realized that GARLIC bases the resulting fake sequences on a lot of biological data. Wanted to test output parameters to optimize file types for sequence analysis.
  * In Garlic1.4 folder, ran the following command to generate multiple sequences in one go with resulting alignment file that includes relevant information about how each TE inserted changes the sequence. (NOTE: there are not specifics for optimizing types of TE changes, so the python script would need to be used to include specific instances instead of random generations)
    * `perl bin/createFakeSequence.pl -m dros6 -s 100000000 -o test_dm6_jun18_100Mb -v -N 3 --align --write_base`
    * can be found as `dros6_test_100Mb.sh` in `/datacommons/yoderlab/programs/Garlic-1.4/Garlic-1.4/scripts`
* Details on job:
`Job ID: 11405994
Cluster: dcc
User/Group: hpk4/dukeusers
State: COMPLETED (exit code 0)
Cores: 1
CPU Utilized: 00:31:12
CPU Efficiency: 99.10% of 00:31:29 core-walltime
Job Wall-clock time: 00:31:29
Memory Utilized: 1.33 GB
Memory Efficiency: 13.33% of 10.00 GB`

* Submitted scripts to generate 10 sequences of 100Mb each for D.mel 6, Human 38, and MyoLuc 2
  * Uploaded scripts to github repository folder

* Started to build RepeatMasker files for sacCer3 genome to try to build a Garlic model for this species
  * IMPORTANT NOTE: **THIS MEANS SCER WILL BE WITH A NEWER VERSION OF REPEATMASKER AND DIFFERENT DATABASE, THINK ABOUT MAKING ALL GENOMES THE SAME RM VERSION**
  * `/hpc/group/yoderlab/hpk4/repeat_modeler/RepeatMasker/RepeatMasker -pa 16 -s -a chromFa/chrII.fa`

  * All RepeatMasker files were generated, but resulting model was incorrect and did not map the repeats.
    * Tried concatenating the files into one as the submission for the repeat file, seems to have worked yet there are errors called for undefined variables (could this be because the GC content is so low in yeast?)
    * See error file at this path: `/datacommons/yoderlab/programs/Garlic-1.4/Garlic-1.4/log` file `garlic_build_sacCerTOT2.err`
  * Ran a test for 100Mb of sacCer sequence (should compare to real sequence to see how different it is) --> inside of Garlic program

## June 24, 2024

* Decided to run newer RepeatMasker with Dfam library on Drosophila genome to have two Drosophila datasets to compare the outputs of Garlic and false positive/negative rates when building models with different RepeatMasker configurations
  * `/hpc/group/yoderlab/hpk4/repeat_modeler/RepeatMasker/RepeatMasker -pa 16 -s -a dm6.RM.fa` *Generating new repeatmasker align file*
  * `` *Making second model with GARLIC*
  * `` *Generating second set of 10 100Mb sequences from Drosophila*

* Started to obtain relevant information for Rice genome simulations
  * Need to file convert
    * Here are links to the UCSC version of the OrySat genome: 
      * https://hgdownload.soe.ucsc.edu/hubs/GCF/001/433/935/GCF_001433935.1/html/
      * https://hgdownload.soe.ucsc.edu/hubs/plants/index.html
      * https://genome.ucsc.edu/cgi-bin/hgTables
      * http://rice.uga.edu/home_news.shtml
    * `wget http://hgdownload.soe.ucsc.edu/admin/exe/linux.x86_64/bigBedToBed`
    * `chmod a+x bigBedToBed`
      * For more help: https://genome.ucsc.edu/goldenPath/help/bigBed.html
      * To run: in the folder with the executable, type `./bigBedToBed file.bb output.bed`
   
## July 9, 2024

* Started to work on OrySat genome --> have the fasta, fasta broken into chromosomes, and simple repeats file. Need to generate RM file. Working on updating RM and RM2 using [this website](https://darencard.net/blog/2022-10-13-install-repeat-modeler-masker/).
  * Note: I removed the older versions of both and will need to retest them now! Hopefully this will also help with the drosophila RM and saccharomyces RM.
  * Will also need to see if I can get a newer version of RepBase incorporated.
  * Will likely need to use the OrySat repeat database with RM to generate the model. Could also consider doing this for Sacc. and Dros.

* Next steps: Need to finsih building RM and RM2. Start with unpacking dfam (https://www.repeatmasker.org/RepeatMasker/, Install step 3). Need to finish the OrySat genome and build the model. Need to re-build the SacCer model and an additional Dros6 model. Plan out the comparisons. Remove 5 sequences from each of the simulations already generated. Then start running!
  * For the conference, we can already look at questions about length of sequence and species. If possible, it would be great to say something about read-type, so aim for next week is to figure out that process!


## July 10, 2024

* Updated RM and RM2 by following the set up steps on RM website and Darren Card website.
  * Dfam 3.8 and Repbase release from 2018
  * Now I have RM 4.1.6 & RM2 2.0.5

* Continued to work on the OrySat genome. Generated the RM align files by running repeatmasker with the `-lib` flag and `-s flag`.
  * Made a full alignment file
  * In order for Garlic to run, had to edit the simple repeats bed file to include 'trf' as the name for each repeat to mirror those on the UCSC site (ensGene format)

Goal for tomorrow: finish OrySat model and start to simulate. Update Scer model with RM `-species fungi` flag and start simulations. Generate new Drosophila model with RM `-species drosophila` flag and start simulations. Map out models and tests on a piece of paper.

## July 11, 2024
* Noticed that the garlic modeling for sacCer and OrySat had a lot of unbound variable once the repeat masker align files were starting to be used.
  * Maybe this is because I did not use the `-inv` flag? Decided to do a trial on chromosomeXV of the yeast genome with the `-inv` flag. 
    * This seemed to help that! Need to redo rice genome repeat masking and saccer genome repeat masking with the -inv flag on to see if that will make the model builds better!
`/hpc/group/yoderlab/hpk4/repeat_modeler/RepeatMasker/RepeatMasker -s -a -inv -pa 16 -e rmblast chrXV.fa `

* Re-ran script to mask SacCer chromosomes and OrySat chromosomes so I can build models once they are completed!

## July 15, 2024
* Tried to run RM on drosophila with species 'drosophila' but the error message explained that the FamDB downloaded partition 0 and no others. Needed to download partition 4 to get flies. Here is how I did that, especially in the case that other partitions are needed later.
  * In work directory: `wget https://www.dfam.org/releases/Dfam_3.8/families/FamDB/dfam38_full.4.h5.gz`
  * In work directory: `gunzip dfam38_full.4.h5.gz`
  * In work directory: `mv dfam38_full.4.h5.gz /hpc/groups/yoderlab/hpk4/repeat_modeler/RepeatMasker/Libraries/famdb`
  * In RepeatMasker folder: `srun -c 2 --pty bash -i`
  * In RepeatMasker folder: `module load Perl/5.34.1-rhel8`
  * In RepearMasker folder: `perl ./configure`

* Tested to see how long it took to generate a 100Mb sequence from the OrySat model (likely similar to MyoLuc but potentially even longer)
  * Started by writing script `/datacommons/yoderlab/programs/Garlic-1.4/Garlic-1.4/orysat_100Mb_test.sh`
  * Needed 71GB of data!!
  * `Job ID: 12611937
Cluster: dcc
User/Group: hpk4/dukeusers
State: COMPLETED (exit code 0)
Cores: 1
CPU Utilized: 00:17:31
CPU Efficiency: 99.24% of 00:17:39 core-walltime
Job Wall-clock time: 00:17:39
Memory Utilized: 70.94 GB
Memory Efficiency: 70.94% of 100.00 GB`

* Ran RM on drosophila genome and generated another drosophila model (upload scripts later)
* Finished 5 sequences for orysat model
* Built new yeast model with RM outputs and generated 5 sequences for yeast model

## July 16, 2024
* Parsed the fastas into individual files for downstream analyses (including base fastas) and renamed files within Garlic program fake_fastas folder
  * Finished dm6_RM, dm6, hg38, myoluc, orysat, & saccer

## July 17, 2024
* Made RepeatModeler script to test on an array of 2 fastas in the fake_fastas folder in the garlic program. See script information under /simulations/test and the example script for future use here.

## July 18, 2024
* Made EDTA script to test on an array of 2 fastas in the fake_fastas folder in the garlic program. See script information under /simulations/test and the example script for future use here.

## July 23, 2024
* Added updated EarlGrey4.4.0 environment to `hpc/group` conda. Tested using script to see if it worked on an input simulated genome.
* Tested EDTA on two base fasta files to see how it worked with new SLURM parameters.
* Sent remaining fastas and base fastas through RepeatModeler script. Need to save directories now as specific databases and run RepeatMasker on them. (Should build script for this!)

## July 24, 2024
* Editing EarlGrey4.4.0 to include the same RepeatMasker as our homemade RepeatModeler software to increase ability to compare the pipelines.

## July 25, 2024
* RepeatMasker update to earlgrey conda did not work correctly with RMblast in earlgrey --> configured with same RMblast as repeatmodeler2 in my hpc folder to see if this solves that incompatibility.
  * It did!

## July 26, 2024
* Submitted first test of array with EarlGrey (seems to be working!!)
* Note: should generate symbolic links for the fastas so it does not store temp genome files in the Garlic1.4 folder

## July 31, 2024
* Finished EarlGrey submissions, some still in progress.
* Made script for splitting insert files by artificial sequence. Next step is to parse into locations to generate gff files.

## August 2, 2024
* Realized the inserts file will be tricky to parse, especially for repeats which are nested. So, generated a script for splitting the log file for each model into the creation of each artificial sequence. It returns two files
  * one which notes the entirety of the sequence's generation (noting GC content, evolution, etc) `/datacommons/yoderlab/programs/Garlic-1.4/Garlic-1.4/log/split_art_logs/*log*.txt`
  * and another that returns a list of each insert with the location in the artificial sequence. `/datacommons/yoderlab/programs/Garlic-1.4/Garlic-1.4/log/split_art_logs/*inserts_list*.txt`
* The next step will be tricky, as the nested sequences that are listed in the `/datacommons/yoderlab/programs/Garlic-1.4/Garlic-1.4/log/split_art_logs/*inserts_list*.txt` file include the specific sequences of the repeat sequences that were inserted into the original specified insert, but not the original repeat's sequence nor any way of specifying which regions correspond to which base pairs in the final sequence.

## August 5, 2024
* Added to the script to use awk to output a file with the inserts which are single copy, no additional inserts, and those that are nested.
* Started to mess around with alignment software to see how to parse the nested sequences. The best so far is using blastn conda environment with the db defined by the individual sequences as in the brackets of the log file and the reference as the lowercase sequence found in the .inserts file. Need to write a script to derive this information.

## Week of August 12, 2024
* `/cwork/' directory is down!
  * In the directory are scripts and temporary files for taking nested repeats and outputting their positions in the garlic genome(s).
    * Need to run this pipeline on all genomes, and then next step is to specify where the full, initial repeat is (it will be the same repeat broken into various parts. Need a script for this!
* In `/datacommons/yoderlab/users/garlic_gffs` there are gff files for all dm6 genomes that went through a second gff generation step that takes the single, non-nested repeats and specifies their location in the genome.
  * Need to double check that they align correctly!

## August 19, 2024
* Starting on short versus long-reads pipeline. Need to download a WGS from D. melanogaster and the reference genome to assess the differences in program ability to detect TEs.
1. Download short read from SRA
  * Load the SRA-toolkit: `module load SRA-Toolkit/3.0.0-rhel8`
  * Download the illumina reads from specific bioproject and biosample [here](https://www.ncbi.nlm.nih.gov/Traces/study/?acc=SAMEA13793103&o=acc_s%3Aa&s=ERR9466181): `fastq-dump --skip-technical --read-filter pass --dumpbase --split-3 --clip --gzip ERR9466181`
  * Other samples downloaded: SRR11906527 (short-reads) & SRR11906525 (long-reads ****SCRIPT)
2. Stats
  * Load FastQC module: `module load FastQC/0.11.7`
    * Run fastqc on interactive node with `-c 4`: `fastqc -o fastqc/ -t 4 *.gz`
3. Find adapter sequence (somewhat unnecessary as Illumina tech now has adapter sequences included in trimmomatic)
  * Load BBMAP module: `module load BBMap/38.63`
    * Run BBMAP: ` bbmerge.sh in1=ERR9466181_pass_1.fastq.gz in2=ERR9466181_pass_2.fastq.gz outa=fastqc/adapters.fa`
4. Trim
  * `conda activate trimmomatic`
    * `trimmomatic PE -threads 4 ERR9466181_pass_1.fastq.gz ERR9466181_pass_2.fastq.gz ERR9466181_pass_1_trimmed.fastq.gz ERR9466181_pass_1un_trimmed.fastq.gz ERR9466181_pass_2_trimmed.fastq.gz ERR9466181_pass_2un_trimmed.fastq.gz ILLUMINACLIP:/hpc/group/yoderlab/hpk4/miniconda3/envs/trimmomatic/share/trimmomatic-0.39-2/adapters/NexteraPE-PE.fa:2:30:10 SLIDINGWINDOW:4:20 MINLEN:50`

## August 26, 2024
* Still working on mapping short and long-reads to the reference drosophila genome
* Working on updating gff_generation script to be more generalized to facilitate quicker submission on the other 4 models (orysat will need to be considered in a different way since the generation was split instead of all in one go)
* After running mapping script Minimap2 with PacBio reads, performed these commands in the `mapping_calling` conda environment of my home directory
  * `samtools sort -o pacbio_aln.bam --write-index pacbio_aln.sam`: gives a bam file from a sam file
  * `samtools bam2fq pacbio_aln.bam > pacbio_aln.fq`: gives a fastq file from a bam file
  * `seqtk seq -A pacbio_aln.fq > pacbio_aln.fa`: gives a fasta file from a fastq file
* Next steps are to run the mapped genomes through each pipeline and see how they compare to known repeat regions in the reference genome (must run this through each pipeline as well)
* Also need to try pulling out known repeat regions following [this idea](https://www.seqanswers.com/forum/bioinformatics/bioinformatics-aa/34315-how-can-i-extract-the-reads-that-map-in-genomic-region).

## September 2 + 3, 2024
* Continuing to work on GFF file generation --> 
  * When trying to run a loop over hg38 sequence 1 + 2 I was able to generate the single and nested TE files from the log
  * The GFF file steps, running though single TEs and nested TEs were tricky
  * On September 3, I was able to add in a command that would turn the terminal to a new directory `cd` command
    * This helped NCBI_Blast which needs to be run in the same folder as the database files!! 
    * Awaiting outputs, then will place into full script to try on sequences 3 + 4 of hg38. If goes well, ready to run on all other sequences!
* EDIT SCRIPT TO INCLUDE AWK FOR NESTED FASTA GRABBING!!!*

## September 4, 2024
* Continuing to work on GFF file generation --> 
  * Edited script for nested sequences to use awk instead of grep to avoid grabbing more than one entry per loop
  * Single TE script is still running, need to update section to only include the sort step once instead of over every inserted sequence
    * Without doing so, the step takes a day per sequence (wayyyy too long)
  * Once finished, will need to add everything to one script again, or include the nested TE blast as a second step
  * Still awaiting outputs, then will place into full script to try on sequences 3 + 4 of hg38. If goes well, ready to run on all other sequences!

## September 9, 2024
* Continuing to work on GFF file generation, all seems to work well!
* Ran full test on 2 hg38 sequences (7 & 8)
* Sent gff files from hg38_7 from Garlic, EarlGrey, and RepeatModeler to Sierra to work on R script.
* Submitted scripts for dm6, dm6_RM, myoluc, and scer. 
  * Need to submit OrySat as well (already split up, so need to decide how to proceed)
* Updated some things on the cluster
* Added READMEs to genomes in datacommons

## September 10, 2024
* Generated consensus fastas from mapped PacBio and Illumina reads
  * `samtools consensus -f fasta in.bam -o cons.fa` from [here](https://www.biostars.org/p/367626/).
  * scripts: consensus.sh
* Put consensus sequences and reference fasta through Repeat Modeler array (need to do the same with EarlGrey & EDTA)
  * scripts: repeat_modeler_array.sh

## September 11, 2024
* Pacbio consensus did not return a good result. Trying to remap using pacbio tools.
* created conda environment
  * requires python 2.7
  * `conda create -n smrtlink`
  * `conda install python=2.7`
  * `conda install -c bioconda pbbam pbmarkdup pbmm2 pbsv pbtk trgt pbcore lima`
* Indexed reference genome
  * `pbmm2 index GCF_000001215.4_Release_6_plus_ISO1_MT_genomic.fasta ref.mmi --preset SUBREAD`
* Mapped with pbmm2
  * `pbmm2 align ../ncbi_dataset/ref.mmi pacbio_fastq.fofn pacbio_pbmm2.bam --sort --rg '@RG\tID:myid\tSM:SRR11906525'`

## September 12, 2024
* Continue to make alignment of pacbio reads using smrtlink software to eventually get a consensus sequence that is not all NNN
* Marked duplicates after sorting
  * `pbmarkdup -r pacbio_pbmm2.bam pacbio_pbmm2.markdup.bam`
  * ended up using a script to do in the background with 60G of memory

## September 17, 2024
* Markdups failed, needed to specify `--ignore-read-names` in script, so did that and submitted to see if it would work
* Also submitted job to get consensus fasta from the re-done pacbio alignment (stats are different for this alignment, wondering if that alone will solve the issue of the NNNNs in the consensus from before)
  * New alignment stats `/datacommons/yoderlab/users/hkania/drosophila/mapped/pacbio/flagstat.pacbio2.txt`

## September 18, 2024
* Markdups ran, but the resulting consensus sequence from that bam did not return anything
* Followed some steps suggested by ChatGPT to build a script to run bcftools and then find the consensus sequence. Submitted the script awaiting return.

## September 20, 2024
* Attempting to download different long reads and align to reference to maintain quality scores --> wondering if by removing that data with dumpbase I made an error... to be determined
  * Link to entire [bioproject](https://trace.ncbi.nlm.nih.gov/Traces/study/?acc=SRP265570&o=acc_s%3Aa)
* Working on fixing bugs in GFF file generation
  * Included fixing the nested_gff.awk script so that there are only 9 resulting columns
  * Included fixing the echo command that prints the full-length nested TE to ensure that the stop position is actually recorded (it was not before due to incorrect variable specification)
* This weekend will make sure things run correctly and then send updated information to Sierra before we meet on Monday

## September 23, 2024
* Submitted _Drosophila_ reference genome to RepeatModeler.
* Tried to see if there is a way to get the consensus from long-reads. So far, out of luck.

## September 24, 2024
* Updated RepeatMasker to v4.1.7 as found [this issue](https://github.com/Dfam-consortium/FamDB/issues/11) where the sequences from famdb are likely not read correctly by RepeatMasker famdb.py script. This could be causing the high number of unknowns output by RepeatModeler and EarlGrey.
* To test this hypothesis, I re-submitted the _Drosophila_ reference genome to RepeatModeler to compare the outputs.
* Worked on generating consensus from long-reads, needed to specify `--mode simple` in `samtools consensus` command
* Submitted first EDTA trial run array over 2 full fastas to see if it runs and the results

## September 27, 2024
* Updated RepeatModeler and RepeatMasker to have 4.1.7 of Masker as well as all Dfam files
* Submitted Drosophila reference genome in that environment to see if we get less unknowns returned
* Edited EDTA scripts after myoluc was completed successfully --> should have human genome to send to Sierra soon!
* Still need to run base fastas in EDTA (submit script once others are completed)

## December 9, 2024
* Returning to arabidopsis genome generation after rice genome gave little TEs in simulated sequences (if successful, need to delete old sequences from orySat)
* found bigBed formats for necessary files (excluding RM file, which will need to be ran on arabidopsis to generate the output file needed for GARLIC)
* downloaded necessary packages to extract BigBedtoBed and downstream files into `/datacommons/yoderlab/programs`
`wget http://hgdownload.soe.ucsc.edu/admin/exe/linux.x86_64/bigBedToBed`
`chmod a+x bigBedToBed`

`wget http://hgdownload.soe.ucsc.edu/admin/exe/linux.x86_64/bedToGenePred`
`chmod a+x bedToGenePred`

`wget http://hgdownload.soe.ucsc.edu/admin/exe/linux.x86_64/genePredToGtf`
`chmod a+x genePredToGtf`

* turn into .gtf and .trf.bed files in `/cwork/hpk4/arabidopsis`

_GTF File_
1. `/datacommons/yoderlab/programs/bedToGenePred test.bed pred`
2. `/datacommons/yoderlab/programs/genePredToGtf file pred test.gtf`

_TRF File_
1. `/datacommons/yoderlab/programs/bigBedToBed araTha1.simpleRepeat.bb araTha1.trf.bed`

* download associated fasta file using ncbi_datasets in home conda environment
`datasets download genome accession GCF_000001735.3 --include genome`

* submitted repeatmasker script for arabidopsis genome using the updated Dfam library to get output alignment files for GARLIC
  * will need to run this for the drosophila and scer genomes to redo GARLIC models

## December 10, 2024
* GARLIC run did not work as the NCBI genome did not use the same nomenclature as the TRF or ensGene files
* Downloaded the correct fasta from https://hgdownload.soe.ucsc.edu/hubs/GCF/000/001/735/GCF_000001735.3/ and then renamed the chromosomes based on the UCSC version [here](https://hgdownload.soe.ucsc.edu/hubs/GCF/000/001/735/GCF_000001735.3/GCF_000001735.3.chromAlias.txt) and finally used seqkit to subset for the 5 chromosomes.
* Sent the new 5 chromosome subsetted genome at `/cwork/hpk4/arabidopsis/fasta/arabidop_auto.fa` through repeatmasker (could also use the UCSC version [here](https://hgdownload.soe.ucsc.edu/hubs/GCF/000/001/735/GCF_000001735.3/GCF_000001735.3.repeatMasker.out.gz) if this does not work, but uses an older version of RM)
* Needed to reformat the trf file and include the non-autosomes. Did so by using awk to change the trf column (4th column) and by using sed to rename the chromosomes in `/cwork/hpk4/arabidopsis/fasta/GCF_000001735.3.fa`
* submitted script to generate arabidopsis simulated sequence `/datacommons/yoderlab/programs/Garlic-1.4/Garlic-1.4/scripts/arabidop_100Mb.sh`
  * was successful!! sequence can be found here `/datacommons/yoderlab/programs/Garlic-1.4/Garlic-1.4/fake_fastas/ara1`
  * went though and mirrored previous naming schema for downstream scripting
* backed up arabidopsis files used to generate GARLIC model to `/datacommons/yoderlab/users/hkania/genome_backups/araTha1` and made a README.md file

## December 11, 2024
* Ran GFF script on arabidopsis and started to run on Human
  * Final arabidopsis GFF at `/datacommons/yoderlab/users/hkania/garlic_gffs/ara1/ara1_artificial_sequence_1_final.gff`
* Realized that GFF script used for poster making in human model was erroneous - it was the EG gff file with GARLIC inserted into the second column. Need to remake the GFF from scratch and test MCC scores again!
* Added files to date to both GitHubs

## December 12, 2024
* Updated GFF file to full extent and uploaded to GitHub [here](https://github.com/hkania/TE_Analyses_Sp2024/blob/main/simulations/scripts/artificial_seq/gff_file_generation/gff_generation.sh).
* Finished hg38 GFF file generation and updated MCC scores [here](https://docs.google.com/document/d/1QbbmyPGZh3xmdBlrDFBS7her-FFm2A-f9JfbQ9SBRng/edit?tab=t.0).
* Started generation of Dros6 model with updated repeatmasker
  * Sent genome through repeatmasker
    * Script at `/cwork/hpk4/new_RM/dros/scripts/repeat_masker.sh`
    * Used the files linked [here](https://github.com/hkania/TE_Analyses_Sp2024/blob/main/simulations/example_data/garlic_build_params/dm6_README.md) and at this path `/datacommons/yoderlab/users/hkania/benchmarking/genome_backups/dm6`
* Started generation of sacCer model with updated repeatmasker
  * Sent each chromosome through repeatmasker
    * Script at `/cwork/hpk4/new_RM/scer/scripts/repeat_masker_array.sh`
    * Used the files linked [here](https://github.com/hkania/TE_Analyses_Sp2024/blob/main/simulations/example_data/garlic_build_params/sacCer3_README.md) and at this path `/datacommons/yoderlab/users/hkania/benchmarking/genome_backups/sacCer3`
* Sent old sacCer through GFF file generation to see if same [output](https://github.com/sierraseifert/TE_Fall24/blob/main/gffs/scer/scer_2_Garlic.gff) as before.

## December 13, 2024
* Uploaded cleaned garlic gff files generated using gff generation script to Sierra's github site
* Made model for s. cerevisiae using updated repeatmasker with full DFAM database
* Generated drosophila 100Mb sequence
* Started to generate s. cerevisiae 100Mb sequence
* Sent drosophila sequence through GFF generation script (to be uploaded once complete)

## December 16, 2024
* Submitted arabidopsis and drosophila genomes through repeatmodeler2 + earlgrey
* Finished drosophila GARLIC GFF file
  * Required 4 manual edits for ncbi_blast nested elements that did not work with the work-count at 4 (all Gypsy or Jockey elements)
      * Within nested elements at stop positions 19122966, 35918152, 46027046, & 89533216
      * Necessitated pulling out each element using commands within the main script, then using an [online aligner](https://en.vectorbuilder.com/tool/sequence-alignment.html) to find where each sequence sat, double checking that the start and end positions were correct using seqkit subseq -r command, and finally updating the GFF file to include these elements and their specific fields to mirror the GFF file output
      * See gff file [here](https://github.com/sierraseifert/TE_Fall24/blob/main/gffs/drosophila/dm6_RM_2_1.Garlic.gff)
* Re-submitted script to generate 100Mb yeast genome, as the node which the old script was running encountered an issue
* Running Scer genome through repeatmasker again to retry the model build. Something is going on
  * This worked! Issue with previous alignment file
* Started on EDTA analyses for all genomes
  * Also redoing human just in case!
  * Step by step - first LTRs, then helitrons, then SINEs
* Submitted scer through GFF file generation script

## December 18, 2024
* Met with Sierra
* Redid arabidopsis 100Mb sequence as some program entered weird letters and messed up the fasta file
* Sent all genomes through EDTA SINE (minus new arabidopsis and scer sequences)
* Sent new arabidopsis and scer sequences through earlgrey
* Cleaned up Sierra's github, including gff nomenclature and README.md file for gff folder
  * Moved gff files to that folder from myotis, dmel old, dmel new, human

**TO DO**
1. Generate new models for sacCer and dm6_RM (x)
  * dm6_RM2 (x)
  * sacCer (x)
2. Generate new simulated sequences for sacCer and dm6_RM (x)
  * dm6_RM2 (x)
  * sacCer (x)
3. Run arabidopsis simulated sequence through gff script to see if it works and how to fix it (x)
4. Fix gff script (x)
5. Re-run arabidopsis simulated sequence through gff script (x)
6. Run new sacCer and dm6_RM simulated sequences through gff script (x)
  * dm6_RM2 (x)
  * sacCer (x)
7. Run old simulated sequences through GFF script to clean up the final GFFs
  * hum (x)
  * scer (x)
  * myoluc, just the end of the program
  * dros6, just the end of the program
8. Upload final GFFs to shared GitHub with Sierra
  * hum (x, -new EDTA)
  * old scer (x, -new EDTA)
  * old dros6 (need to upload Garlic + EDTA)
  * myoluc (need to upload Garlic + EDTA)
  * arabidopsis (need to update with new sequences)
  * new scer (need to update with new sequences)
  * dros6_RM2 (x, -EDTA)
9. Move onto downstream analyses
  * Includes 
    * RM2, (need to do scer, arabidop)
    * EG, (need to do scer, arabidop)
    * and EDTA runs (finish all, and also do arabidop & scer)
  * Includes stats
  * Includes plotting
10. Upload repeatmodeler fasta files to github


-------------------
-------------------
-------------------

# Mobile DNA ReSubmission!

## September 22, 2025
* After much trial and error, I was able to get snakemake 9.11 working with slurm!
  * Goal: to get the snakemake to also run Garlic if someone wants to have it start with a new genome!
  * So far, I updated snakemake to 9.11.4 & created a slurm profile that works to submit the garlic GFF generation job to the cluster.
    * Need to be aware of: (1) you must provide a yaml file for the NCBI blast+ conda environment (which will be provided to users if they decide to go this route) (2) you must have the environment generated in a directory that is within a compatible file system. For example, if the environment is written to /work on the Duke cluster the snakemake will fail! (3) you need to install the [slurm executor pluggin](https://snakemake.github.io/snakemake-plugin-catalog/plugins/executor/slurm.html) in order for the slurm profile to be read correctly.