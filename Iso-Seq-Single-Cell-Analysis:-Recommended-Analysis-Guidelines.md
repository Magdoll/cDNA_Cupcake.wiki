Last Updated: 01/30/2019

**NOTE: The guidelines on this wiki are NOT officially supported by PacBio and are constantly evolving. Please check back often for updates! For any issues or bugs, please use [Issues](https://github.com/Magdoll/cDNA_Cupcake/issues) with the title [SingleCell].**


***

1. <a href="#ccs">Generate CCS Reads</a>
1. <a href="#lima"> Detect and Remove 5' and 3' Primers</a>
1. <a href="#umi">Detect UMIs and Cell Barcodes</a>
1. <a href="#refine">Remove polyA Tail and Artificial Concatemers</a>
1. <a href="#align">Align to Genome</a>
1. <a href="#collapse">Collapse into Unique Transcripts</a>
1. <a href="#sqanti">Compare Against Annotation</a>
1. <a href="#filter">Filter Artifacts</a>
1. <a href="#collate">Process into CSV Report and UMI/BC Error Correction</a>

***

***

## Prerequisites

* BioPython
* bamtools
* pysam
* PacBio's pbcore libary (from [SMRT Analysis](https://www.pacb.com/software) or through [pbbioconda](https://github.com/PacificBiosciences/pbbioconda))
* PacBio's [isoseq3](https://github.com/PacificBiosciences/isoseq3), which must be v3.1.0 or later!
* cDNA_Cupcake (this repository)


If you have SMRT Analysis installed, you already have pysam and pbcore. Otherwise, I highly recommend using [AnaConda](https://www.anaconda.com/) to install pysam, pbcore, and isoseq3 through [pbbioconda](https://github.com/PacificBiosciences/pbbioconda).

The Cupcake scripts for single cell are all in [cDNA_cupcake/singlecell subdirectory](https://github.com/Magdoll/cDNA_Cupcake/tree/master/singlecell) and do **not** require installation. You can execute the scripts directly.

Following is an example of installing BioPython, pysam and pbcore through BioConda, then downloading cDNA_Cupcake:

```
# First, launch Conda environment 
$ source activate anaCogent5.2
(anaCogent5.2)-bash-4.1$

# Install BioPython
(anaCogent5.2)-bash-4.1$ conda install -n anaCogent5.2 biopython

# Install pysam, bamtools, pbcore, and isoseq3
(anaCogent5.2)-bash-4.1$ conda install -n anaCogent5.2 -c bioconda pbcore
(anaCogent5.2)-bash-4.1$ conda install -n anaCogent5.2 -c bioconda bamtools    
(anaCogent5.2)-bash-4.1$ conda install -n anaCogent5.2 -c bioconda pysam  
(anaCogent5.2)-bash-4.1$ conda install -n anaCogent5.2 -c bioconda isoseq3      

# Download cDNA_Cupcake from GitHub
(anaCogent5.2)-bash-4.1$ git clone https://github.com/Magdoll/cDNA_Cupcake.git

# Installation of cDNA_Cupcake is optional, 
# only if you are doing further processing after mapping to genome
(anaCogent5.2)-bash-4.1$ cd cDNA_Cupcake
(anaCogent5.2)-bash-4.1$ python setup.py build
(anaCogent5.2)-bash-4.1$ python setup.py install
```


## Tutorial


For this tutorial, we assume that the UMIs and cell barcodes (BCs) are on the 3' end, between the polyA tail and 3' primer. The UMIs and BCs can be of any length.


![single_cell_workflow](https://github.com/Magdoll/images_public/blob/master/github_isoseq3_wiki_figures/single_cell_tutorial_fig1.png)




<a name="ccs"/>

### 1. Generate CCS Reads

Generate CCS reads. You can use either SMRT Link, SMRT Analysis, or [CCS through pbbioconda](https://github.com/PacificBiosciences/pbbioconda). The suggested parameters are:

* Minimum Number of Passes  = 1
* Minimum Predicted Accuracy  = 0.8
* Minimum Subread Length = 50
* Maximum Subread Length = 21000
* Polish CCS = ON
* Emit individual QVs = ON

The output from running CCS is either a `ccs.bam` or a ConsensusReadSet `ccs.consensusreadset.xml`. Multiple CCS bams can be combined into a single ConsensusReadSet dataset.

<a name="lima"/>

### 2. Detect and Remove 5' and 3' Primers

We use the [lima tool](https://github.com/PacificBiosciences/barcoding) to remove the 5' and 3' cDNA primers. 

Note that the primers **must** contain both the primers and potential 5' overhang. For example, for the Clontech SMARTer cDNA kit, the 5' overhang is `ATGGG` and should be included as part of the primer sequence. See the example `primers.fasta` file below:

```
>5p
AAGCAGTGGTATCAACGCAGAGTGAATGGG
>3p
GTACTCTGCGTTGATACCACTGCTT
```

The command is:

```
lima --isoseq --dump-clips ccs.bam primers.fasta output.bam
```

The output files are `output.5p--3p.bam`. If you have multiple primer pairs (for example, if you multiplexed the library), please include **all** primer pairs. Note that multiplexing barcodes, which are **known**, are treated differently from single cell barcodes, which are **unknown**.


<a name="umi"/>

### 3. Detect UMIs and Cell Barcodes

The script usage is:
```
usage: clip_out_UMI_cellBC.py [-u UMI_LEN] [-b BC_LEN]
       [--umi_type {A3,G5}]
       [--bc_rank_file BC_RANK_FILE]
       bam_filename output_prefix
```
where `-u` denotes the UMI length and `-b` denotes the cell BC length. For now, use `--umi_type A3` to indicate that the UMI and BC is on the 3' end after the polyA tail.

If you have matching Illumina data, you can optionally provide a tab-delimited file with the following fields:

```
cell_barcode top_ranked
CTGATCCTTGAC    Y
GTGGCAAACCTA    Y
GTCACGACAAAT    N
CGCCAAAGTGAG    N
```

**NOTE:** Be aware of the orientation of the provided cell BCs. For `--bc_rank` they should be listed in 5' --> 3' orientation. For example, in [Dropseq](http://mccarrolllab.org/dropseq/) it would be the `JJJJJJJJJJJJ` portion in `5’–Bead–Linker-TTTTTTTAAGCAGTGGTATCAACGCAGAGTACJJJJJJJJJJJJNNNNNNNNTTTTTTTTTTTTTTTTTTTTTTTTTTTTTT-3’`. In the output file you see later, that would be matched to the Iso-Seq extracted column `BC_rev` which is shown in 5'-3' orientation. 


```
python <path_to>/cDNA_Cupacke/singlecell/clip_out_UMI_cellBC.py \
    output.5p--3p.bam my_output -u 9 -b 12 \
    --umi_type A3 \
    --bc_rank ShortRead.cell_rank.txt
```

This will generate a `my_output.trimmed.bam` BAM output and `my_output.trimmed.csv` report file as shown below:


| id | clip_len | extra | UMI | BC | BC_rev | BC_match | BC_top_rank |
| -- | -------- | ----- | --- | -- | ------ | -------- | ----------- |
| m54119_190116_020610/71566268/ccs | 21 | NA | CCCCACGTT | ATGTCGTGGGAC | GTCCCACGACAT | Y | Y |
| m54119_190116_020610/71566273/ccs | 21 | NA | CCTCAGTCA | GCTGGGTAGGTA | TACCTACCCAGC | Y | N |
| m54119_190116_020610/71566294/ccs | 22 | T | TTACTCACA | CCTGTATTCCAA | TTGGAATACAGG | N | N |


* `clip_len` is the length of sequence between the polyA tail and (trimmed) 3' primer end. Usually `clip_len = UMI length + BC length`, but in the case where the polyA tail signal isn't clean or the 3' primer wasn't trimmed properly, the length may vary as you can see here. 
* The `extra` column shows any additional bases that are between the polyA tail end and the expected UMI sequence. 
* The `UMI` and `BC` columns show the clipped UMI and cell BC sequence, respectively. 
* The `BC_match` and `BC_top_rank` columns indicate whether the cell BC matches the given short read BC file and whether that BC is top ranked. Both columns will be `N` if `--bc_rank` was not given.


<a name="refine"/>

### 4. Remove polyA Tail and Artificial Concatemers

We use `isoseq3 refine` to remove polyA tail and artificial concatemers:

```
isoseq3 refine my_output.trimmed.bam primers.fasta flnc.bam --require-polya
```

Now we can convert the `flnc.bam` output into fasta:

```
bamtools convert -format fasta -in flnc.bam > flnc.fasta
```

Now, `flnc.fasta` is the full-length, non-concatemer FASTA file you can use to align back to the genome for analysis!


The following steps are optional. 

![](https://github.com/Magdoll/images_public/blob/master/github_isoseq3_wiki_figures/single_cell_tutorial_fig2.png) 


<a name="align"/>

### 5. Align to Genome

Please read the [aligner tutorial](https://github.com/Magdoll/cDNA_Cupcake/wiki/Best-practice-for-aligning-Iso-Seq-to-reference-genome:-minimap2,-GMAP,-STAR,-BLAT) for recommendations. We currently recommend using [minimap2](https://github.com/lh3/minimap2), which comes with SMRT Analysis (v6.0.0 and later) or can be installed via [GitHub](https://github.com/lh3/minimap2).

```
minimap2 -t 30 -ax splice -uf --secondary=no -C5 \
   hg38.fasta flnc.fasta \
   > flnc.fasta.sam \
  2> flnc.fasta.sam.log
```

<a name="collapse"/>

### 6. Collapse into Unique Transcripts

We use [Cupcake ToFU](https://github.com/Magdoll/cDNA_Cupcake/wiki/Cupcake-ToFU:-supporting-scripts-for-Iso-Seq-after-clustering-step) to collapse the mapped FLNC reads into unique transcripts. Read the [Cupcake ToFU wiki](https://github.com/Magdoll/cDNA_Cupcake/wiki/Cupcake-ToFU:-supporting-scripts-for-Iso-Seq-after-clustering-step) for more details on each script.

```
sort -k 3,3 -k 4,4n flnc.sam > flnc.sorted.sam
collapse_isoforms_by_sam.py --input flnc.fasta \
      -s flnc.sorted.sam -c 0.99 -i 0.95 -o flnc.5merge
```

<a name="sqanti"/>

### 7. Compare Against Annotation

We use SQANTI to annotate each unique transcript against an annotation. I personally use [SQANTI2](https://github.com/Magdoll/SQANTI2), but you can also use the original [SQANTI](https://bitbucket.org/ConesaLab/sqanti) as the output files are identical. The difference is that SQANTI2 allows the use of `minimap2` for alignment, while SQANTI uses the slower GMAP. I'm also actively developing SQANTI2 to include more bells and whistles.

To run SQANTI, you **must** provide a GTF annotation and a reference genome fasta.

```
python sqanti_qc2.py -t 30 flnc.5merge.collapsed.rep.fa \
    gencode.v28.annotation.gtf hg38.fa
```

The output from SQANTI/SQANTI2 are `flnc.5merge.collapsed.rep_classification.txt`, `flnc.5merge.collapsed.rep_junctions.txt`, and a PDF file `flnc.5merge.collapsed.rep_sqanti_report.pdf`.


<a name="filter"/>

### 8. Filter Artifacts

This step is optional, but I recommend using SQANTI/SQANTI2 filter to remove library artifacts. These are artifacts that can only be detected after mapping back to the genome, including intrapriming (accidental priming off genomic 'A's), RT switching artifacts, and mismapping to non-canonical junctions.

```
python sqanti_filter2.py \
     flnc.5merge.collapsed.rep_classification.txt \
     flnc.5merge.collapsed.rep.renamed.fasta 
```

The output filtered fasta file is `flnc.5merge.collapsed.rep_classification.filtered_lite.fasta`, which we can run through SQANTI/SQANTI2 again to generate an annotation report:

```
python sqanti_qc2.py -t 30 \
     flnc.5merge.collapsed.rep_classification.filtered_lite.fasta \ 
     gencode.v28.annotation.gtf hg38.fa
```

<a name="collate"/>

### 9. Process into CSV Report and UMI/BC Error Correction

We then use the [Cupcake/singlecell]() scripts to generate a collated CSV file that links each mapped FLNC read to its classified genes and transcripts based on SQANTI/SQANTI2's output:

```
python <path_to>/cDNA_Cupcake/singlecell/collate_FLNC_gene_info.py \
       flnc.5merge.collapsed.group.txt \
       my_output.trimmed.csv \
       flnc.5merge.collapsed.rep_classification.filtered_lite_classification.txt \
       my_output.trimmed.annotated.csv
```

Following is an example output CSV:
```
id      pbid    transcript      gene    category        ontarget        UMI     BC
m54119_190116_222551/32703269/ccs PB.19948.2 ENST00000614502.4 PDLIM2 full-splice_match NA TGAACCCG TGTAATGTGGGG
m54119_190116_222551/71304002/ccs PB.21392.2 ENST00000497825.5 RPL12 full-splice_match NA GCCTTACC GCTCAAAGGCGT
m54119_190116_222551/57868370/ccs PB.3342.5 ENST00000301935.9 UBXN1 full-splice_match NA TATGTTAA TACGTATTCCTC
```

You can then optionally apply a simple error correction to the UMIs and BCs:

```
python <path_to>/cDNA_Cupcake/singlecell/UMI_BC_error_correct.py \
        my_output.trimmed.annotated.csv \
        my_output.trimmed.annotated.corrected.csv
```

This adds two additional columns, `UMI_ed` and `BC_ed` to the CSV file.

At this point, the output `my_output.trimmed.annotated.corrected.csv` can be imported into tools like R for manipulation. Happy analyzing!