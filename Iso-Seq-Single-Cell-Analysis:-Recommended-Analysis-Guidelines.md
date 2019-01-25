Last Updated: 01/25/2019

**NOTE: The guidelines on this wiki is NOT officially supported by PacBio and is constantly evolving. Please check back often for updates! For any issues or bugs, please use [Issues](https://github.com/Magdoll/cDNA_Cupcake/issues) with the title [SingleCell].**


***

## Prerequisite

* BioPython
* pysam
* PacBio's pbcore libary (from [SMRTAnalysis](https://www.pacb.com/software) or through [pbbioconda](https://github.com/PacificBiosciences/pbbioconda))
* cDNA_Cupcake (this repository)


If you have SMRTAnalysis installed, you already have pysam and pbcore. Otherwise, I highly recommend using BioConda to install pysam and pbcore through [pbbioconda](https://github.com/PacificBiosciences/pbbioconda).

The Cupcake scripts for single cell are all in [singlecell](https://github.com/Magdoll/cDNA_Cupcake/tree/master/singlecell) and does not require installation. You can execute the scripts directly.


## Detecting UMIs and Cell Barcodes


For this tutorial, we will assume that the UMIs and cell barcodes (BCs) are on the 3' end, between the polyA tail and 3' primer. The UMIs and BCs can be of any length.


![single_cell_workflow](https://github.com/Magdoll/images_public/blob/master/github_isoseq3_wiki_figures/single_cell_tutorial_fig1.png)

