Last Updated: 11/08/2016

### What is Cupcake ToFU?

Cupcake ToFU is a set of supporting scripts for processing Iso-Seq data that have gone through the CCS -> classify -> cluster process. The expected input is HQ (high-quality) isoform sequences, usually with the filename `hq_isoforms.fastq` or `all_quivered.hq.fastq`.

Cupcake ToFU is not Iso-Seq! If you have raw movie files and need access to Iso-Seq, please refer to the [Iso-Seq SA3 wiki](https://github.com/Magdoll/IsoSeq_SA3).

#### Do you need SMRTAnalysis/SMRTLink to run Cupcake ToFU?

No! Cupcake ToFU is not Iso-Seq. It is a set of downstream supporting scripts. You will need to compile and install it, but it only requires other scripts in the same repository and BioPython.

#### How is Cupcake ToFU different from the scripts provided in the old [cDNA_primer](https://github.com/pacificbiosciences/cDNA_primer) repo?

The old [cDNA_primer](https://github.com/pacificbiosciences/cDNA_primer) was designed to work for data coming out of SMRTAnalysis 2.x (SMRTPortal, RS2 data) and is no longer being actively developed. This new set of scripts is designed to work for data coming out of SMRTAnalysis 3.x+ (SMRTLink, Sequel or RS2 P6-C4 data that have been converted to BAM). It is currently in active development.


### Installing Cupcake ToFU