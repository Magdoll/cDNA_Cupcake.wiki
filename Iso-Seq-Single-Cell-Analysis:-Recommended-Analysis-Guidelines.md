Last Updated: 01/25/2019

**NOTE: The guidelines on this wiki is NOT officially supported by PacBio and is constantly evolving. Please check back often for updates! For any issues or bugs, please use [Issues](https://github.com/Magdoll/cDNA_Cupcake/issues) with the title [SingleCell].**


***

## Prerequisite

* BioPython
* bamtools
* pysam
* PacBio's pbcore libary (from [SMRTAnalysis](https://www.pacb.com/software) or through [pbbioconda](https://github.com/PacificBiosciences/pbbioconda))
* cDNA_Cupcake (this repository)


If you have SMRTAnalysis installed, you already have pysam and pbcore. Otherwise, I highly recommend using [AnaConda](https://www.anaconda.com/) to install pysam and pbcore through [pbbioconda](https://github.com/PacificBiosciences/pbbioconda).

The Cupcake scripts for single cell are all in [cDNA_cupcake/singlecell subdirectory](https://github.com/Magdoll/cDNA_Cupcake/tree/master/singlecell) and does not require installation. You can execute the scripts directly.

Here is an example of installing BioPython, pysam and pbcore through BioConda then downloading cDNA_Cupcake.

```
# First, launch Conda environment 
$ source activate anaCogent5.2
(anaCogent5.2)-bash-4.1$

# Install BioPython
(anaCogent5.2)-bash-4.1$ conda install -n anaCogent5.2 biopython

# Install pysam, bamtools and pbcore
(anaCogent5.2)-bash-4.1$ conda install -n anaCogent5.2 -c bioconda pbcore
(anaCogent5.2)-bash-4.1$ conda install -n anaCogent5.2 -c bioconda bamtools    
(anaCogent5.2)-bash-4.1$ conda install -n anaCogent5.2 -c bioconda pysam       

# Download cDNA_Cupcake from GitHub
(anaCogent5.2)-bash-4.1$ git clone https://github.com/Magdoll/cDNA_Cupcake.git
```


## Detecting UMIs and Cell Barcodes


For this tutorial, we will assume that the UMIs and cell barcodes (BCs) are on the 3' end, between the polyA tail and 3' primer. The UMIs and BCs can be of any length.


![single_cell_workflow](https://github.com/Magdoll/images_public/blob/master/github_isoseq3_wiki_figures/single_cell_tutorial_fig1.png)



### 1. Generate CCS Reads

Generate CCS reads. You can use either SMRT Link, SMRT Analysis, or [CCS through pbbioconda](https://github.com/PacificBiosciences/pbbioconda). The suggested parameters are:

* Minimum Number of Passes  = 1
* Minimum Predicted Accuracy  = 0.8
* Minimum Subread Length = 50
* Maximum Subread Length = 21000
* Polish CCS = ON
* Emit individual QVs = ON

The output from running CCS is either a `ccs.bam` or a ConsensusReadSet `ccs.consensusreadset.xml`. Multiple CCS bams can be combined into a single ConsensusReadSet dataset.


### 2. Detect and Remove 5' and 3' Primers

We will use the [lima tool](https://github.com/PacificBiosciences/barcoding) to remove the 5' and 3' cDNA primers. 

Note that the primers must contain both the primers and potential 5' overhang. For example, for the Clontech SMARTer cDNA kit, the 5' overhang is `ATGGG` and should be included as part of the primer sequence. See the example `primers.fasta` below:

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

The output files will be `output.5p--3p.bam`. If you have multiple primer pairs (for example, if you multiplexed the library), please include all primer pairs. Note that multiplexed barcodes, which are *known*, are treated differently from single cell barcodes which are *unknown*.
