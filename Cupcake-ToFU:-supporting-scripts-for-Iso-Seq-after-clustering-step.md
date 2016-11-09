Last Updated: 11/08/2016

### Python Requirement
* BioPython
* Installation of the Cupcake repository

### What is Cupcake ToFU?

Cupcake ToFU is a set of supporting scripts for processing Iso-Seq data that have gone through the CCS -> classify -> cluster process. The expected input is HQ (high-quality) isoform sequences, usually with the filename `hq_isoforms.fastq` or `all_quivered.hq.fastq`.

Cupcake ToFU is not Iso-Seq! If you have raw movie files and need access to Iso-Seq, please refer to the [Iso-Seq SA3 wiki](https://github.com/Magdoll/IsoSeq_SA3).

#### Do you need SMRTAnalysis/SMRTLink to run Cupcake ToFU?

No! Cupcake ToFU is not Iso-Seq. It is a set of downstream supporting scripts. You will need to compile and install it, but it only requires other scripts in the same repository and BioPython.

#### How is Cupcake ToFU different from the scripts provided in the old [cDNA_primer](https://github.com/pacificbiosciences/cDNA_primer) repo?

The old [cDNA_primer](https://github.com/pacificbiosciences/cDNA_primer) was designed to work for data coming out of SMRTAnalysis 2.x (SMRTPortal, RS2 data) and is no longer being actively developed. This new set of scripts is designed to work for data coming out of SMRTAnalysis 3.x+ (SMRTLink, Sequel or RS2 P6-C4 data that have been converted to BAM). It is currently in active development.

#### What does Cupcake ToFU scripts do?

Understand that, after running through the Iso-Seq pipeline, you should now have the HQ isoform sequences. Each sequence is assumed to be 
* Full-length (as indicated by presence of cDNA primers)
* High-quality (predicted accuracy by default is >= 99%)
* Supported by 2 or more FL reads (unless you changed the default or are using older versions).

But it is possible that **some sequences represent identical/redundant isoforms**, so the number of sequences in `hq_isoforms.fastq` is not necessarily an accurate estimate of the number of unique isoforms. There are two main reasons for this:
* Clustering algorithm (ICE) tradeoff between sensitivity and specificity. 
* Natural 5' degradation in RNA. 

So, the recommended next steps are:

1. <a href="https://github.com/PacificBiosciences/cDNA_primer/wiki/Aligner-tutorial:-GMAP,-STAR,-BLAT,-and-BLASR">Map isoforms to reference genome using GMAP or STAR</a>
2. <a href="#collapse">Collapse identical isoforms to obtain final set of unique, full-length, high-quality isoforms</a>
3. <a href="#count">Obtain associated count information for each unique isoform</a>
4. [Robust ORF prediction using ANGEL](https://github.com/PacificBiosciences/ANGEL)
5. Fusion finding -- tutorial to come soon

Cupcake TOFU provides support for step (2), (3), and (5). 

### Installing Cupcake ToFU