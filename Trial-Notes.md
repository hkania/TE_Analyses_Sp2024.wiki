## Here are notes from trials of the analyses Hannah will perform in Spring 2024.

# Unmapped Reads

## April 8, 2024
* Built a database with repeats from Repbase to blast the assemblies against
* For Petricky1 in /work/hpk4/megahit/petriky1/P1_S17_SE_assembly/final.contigs.fa
`blastn -query /work/hpk4/megahit/petriky1/P1_S17_SE_assembly/final.contigs.fa -db repbase_ncbi -out ../petriky1_blastn.txt -outfmt 6`
  * outfmt 6 flag provides a readable format with hits
    * Query ID, subject ID, % identity, alignment length, mismatches, gap openings, query start, query end, subject start, subject end, e-value, bit score 
  * repbase_ncbi assumes location /cwork/hpk4
  * Used [this website](https://conmeehan.github.io/blast+tutorial.html) for help.

# Genome Simulations

## April 2, 2024
* For the .py script (https://github.com/IOB-Muenster/denovoTE-eval/blob/main/random_sequence_TEs.py) lines 52-61 are where to specify the 'random sequence.' The challenge will be to remove this random generation and simply input the TEs.