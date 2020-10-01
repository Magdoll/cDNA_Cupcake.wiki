Last Updated: 10/01/2020

Tutorial data can be [downloaded here](https://downloads.pacbcloud.com/public/dataset/ISMB_workshop)

## 1. isoseq3

Official [IsoSeq(3)](https://github.com/PacificBiosciences/IsoSeq) documentation.

```
alias ls='ls --color'
module load isoseq3
source activate isoseq3-3.4.0
mkdir /share/workshop/isoseq_workshop/$USER/isoseq3
cd /share/workshop/isoseq_workshop/$USER/isoseq3
ln -s /share/biocore/workshops/2020_September_IsoSeq/hg38.fa .
ln -s /share/biocore/workshops/2020_September_IsoSeq/isoseq3/alz.ccs.bam .
ln -s /share/biocore/workshops/2020_September_IsoSeq/isoseq3/isoseq_primers.fasta .
cp /share/biocore/workshops/2020_September_IsoSeq/isoseq3/run.sh .
```

If you need to remove a file or symbolic link, use `rm <filename>`. But be careful that if you remove a symbolic link - the actual file is still there. If you remove a physical file, the file is gone.

Use `cat run.sh` to look at the commands we are gonna run.

*NOTE: one command in this file will fail - can you identify and fix it?*


**Practice 1.1.** Check the isoseq3 version in your environment

```
isoseq3 --version
```

**Practice 1.2.** Run through [isoseq3 steps](https://github.com/PacificBiosciences/IsoSeq/blob/master/isoseq-clustering.md#step-2---primer-removal-and-demultiplexing), starting from `lima` to `isoseq3 cluster` output.

**Practice 1.3.** Learn to use `pbmm2` and `isoseq3 collapse` to align isoseq3 cluster output (HQ isoforms) to the reference genome, collapse to produce the GFF output. Find the section in [SMRT Tools documentation](https://www.pacb.com/support/software-downloads/) that describes how to do this.

**Practice 1.4.** Learn to visualize the GFF output using [IGV](https://software.broadinstitute.org/software/igv/download) and [UCSC Genome Browser](https://genome.ucsc.edu/). 
* Can you change the track name?
* Can you change the track colors? 
* Can you navigate to a specific gene (ex: USP11)

*NOTE: you may need to delete the comments (the beginning lines starting with `#` in the GFF file) for IGV to show the exon chain properly. It'll work just fine in UCSC without modification.*

## 2. Cupcake Fun

Remember to deactivate the previous conda env and load Cupcake module

```
conda deactivate
module load cdna_cupcake/13.0.0
source activate cdna_cupcake-13.0.0
cd /share/workshop/isoseq_workshop/$USER/isoseq3
```

**Practice 2.1.** Practice reverse complementing sequences using [revcomp.py](https://github.com/Magdoll/cDNA_Cupcake/wiki/Sequence-Manipulation-Wiki#reverse-complement-sequences)

```
revcomp.py ATGGGG
revcomp.py CGAGAATT
```

**Practice 2.2.** Practice getting sequence length statistics using [get_seq_stats.py](https://github.com/Magdoll/cDNA_Cupcake/wiki/Sequence-Manipulation-Wiki#sumlen). What is different about the three commands below? What are they trying to do?

```
get_seq_stats.py --help
get_seq_stats.py alz.polished.hq.fasta
get_seq_stats.py -b 100 alz.polished.hq.fasta
```

**Practice 2.3.** Practice using [get_seqs_from_list](https://github.com/Magdoll/cDNA_Cupcake/wiki/Sequence-Manipulation-Wiki#get) by making a sequence ID list you want to extract

We will practice by extracting the first 5 sequences from the isoseq3 output HQ fasta file.

```
get_seqs_from_list.py --help
grep ">" alz.polished.hq.fasta | head -n 5 | sed 's/ .*//' | sed 's/>//' > ids.txt
get_seqs_from_list.py alz.polished.hq.fasta ids.txt | more
```

Try running the complicated `grep` line one segment at a time - what do you get when you do the commands below?

```
grep ">" alz.polished.hq.fasta 
grep ">" alz.polished.hq.fasta | head -n 5 
grep ">" alz.polished.hq.fasta | head -n 5 | sed 's/ .*//' 
grep ">" alz.polished.hq.fasta | head -n 5 | sed 's/ .*//' | sed 's/>//'
cat ids.txt
```



**Practice 2.4.** Practice converting between fasta <-> fastq using [fa2fq.py and fq2fa.py](https://github.com/Magdoll/cDNA_Cupcake/wiki/Sequence-Manipulation-Wiki#convert-between-fasta-and-fastq-format)

```
cp isoseq_primers.fasta test.fasta
fa2fq.py test.fasta
cat test.fastq
fq2fa.py test.fastq
cat test.fasta
```


**(BONUS) Practice 2.5.** Alternative way to get collapsed GFFs - using [collapse_isoforms_by_sam.py](https://github.com/Magdoll/cDNA_Cupcake/wiki/Cupcake:-supporting-scripts-for-Iso-Seq-after-clustering-step#collapse). Use the same dataset from Practice 1.3 to practice this. 

*NOTE: the output GFF can differ slightly due to implementation differences between Cupcake collapse and isoseq3 collapse.*

This will require you to install Cupcake.
```
cd ~/
mkdir mylib
git clone https://github.com/Magdoll/cDNA_Cupcake.git
cd cDNA_Cupcake
python setup.py build
python setup.py install --prefix=~/mylib
export PATH=$PATH:~/mylib/bin
export PYTHONPATH=$PYTHONPATH:~/mylib/lib/python3.8/site-packages/cupcake-13.0.0-py3.8-linux-x86_64.egg/cupcake
```

You can check that you have Cupcake installed and the `$PATH` variable set correctly by:

```
$ which collapse_isoforms_by_sam.py
<home_dir>/mylib/bin/collapse_isoforms_by_sam.py
```

## 3. Cogent

```
conda deactivate
module load cogent
source activate cogent-7.0.0
mkdir /share/workshop/isoseq_workshop/$USER/cogent
cd /share/workshop/isoseq_workshop/$USER/cogent
ln -s /share/biocore/workshops/2020_September_IsoSeq/Cogent/test_human.fasta .
ln -s /share/biocore/workshops/2020_September_IsoSeq/Cogent/test_human.gff .
cp /share/biocore/workshops/2020_September_IsoSeq/Cogent/run.sh .
```

**Practice 3.1.** Check Cogent version by typing `reconstruct_contig.py --version`

**Practice 3.2.** Run [gene family finding](https://github.com/Magdoll/Cogent/wiki/Running-Cogent#findsmall). How many input sequences are there? How many partitions (gene families) is produced?

You can just run the two commands in `run.sh` for this.

**Practice 3.3.** Run [coding genome reconstruction](https://github.com/Magdoll/Cogent/wiki/Running-Cogent#recon). How many reconstructed contigs are there for each partition?

*NOTE: run.sh does not contain the commands to do this, you will need to figure that out yourself! *
*HINT*: it will involve the following commands: `cd <SOMETHING_SOMETHING>` to get you into a directory, 
then `reconstruct_contigs.py .` to run the results

**(BONUS) Practice 3.4.** Align both the input (`in.trimmed.fa`) and output (`cogent2.fa`) to the ref genome hg38. Convert the SAM file either to BAM (using samtools) or GFF (using `sam_to_collapsed_gff.py` from Cupcake) and visualize it in IGV or UCSC Genome Browser.


## 4. Single Cell

Official [isoseq3 UMI/single cell documentation](https://github.com/PacificBiosciences/IsoSeq/blob/master/isoseq-deduplication.md)

```
conda deactivate
module load isoseq3
source activate isoseq3-3.4.0
mkdir /share/workshop/isoseq_workshop/$USER/singlecell
cd /share/workshop/isoseq_workshop/$USER/singlecell
ln -s /share/biocore/workshops/2020_September_IsoSeq/singlecell/ccs.bam .
ln -s /share/biocore/workshops/2020_September_IsoSeq/singlecell/primers.fasta .
cp /share/biocore/workshops/2020_September_IsoSeq/singlecell/run.sh .
```

**Practice 4.1.** Use `cat run.sh` to look at the commands you'll be running. What commands do you already recognize?

*NOTE: you will not be able to run the last two commands as it requires running SQANTI3 and Cupcake, and you will learn SQANTI3 tomorrow*

**Practice 4.2.** Type `isoseq3 tag --help`. What are the parameters for this command? What is the input and output? You can also refer to the [isoseq3 tag documentation](https://github.com/PacificBiosciences/IsoSeq/blob/master/isoseq-deduplication.md#step-3---tag)

**Practice 4.3.** Similar to 4.2, but do it for `isoseq3 dedup --help`.

**Practice 4.4.** Run through the first 4 commands in *run.sh*. What is the output of the final command? 

**(BONUS) Practice 4.5.** Run through line 5-7 in *run.sh*. This requires having already completed *(BONUS) Practice 2.5**.

The commands below sets the environment up to have access to [minimap2](https://github.com/lh3/minimap2) and cupcake.

```
conda deactivate
module load cdna_cupcake/13.0.0
module load minimap2
export PATH=$PATH:~/mylib/bin
export PYTHONPATH=$PYTHONPATH:~/mylib/lib/python3.8/site-packages/cupcake-13.0.0-py3.8-linux-x86_64.egg/cupcake
cd /share/workshop/isoseq_workshop/$USER/singlecell
ln -s /share/biocore/workshops/2020_September_IsoSeq/hg38_mm10.fasta .
```

Then you can run line 5-7 in *run.sh*. 


