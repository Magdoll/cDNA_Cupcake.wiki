Welcome to the cDNA_Cupcake wiki!

Last Updated: 10/02/2019

## What is cDNA_Cupcake

This is a GitHub repo and (mostly independent) Python/R scripts that I personally use on a daily basis to make my life easier. Most of the code is very simple, less than 20 lines, and does some kind of basic processing like reverse complementing a sequence. Since I work mostly with [PacBio transcriptome (Iso-Seq data)](https://github.com/PacificBiosciences/cDNA_primer/wiki), these are all used for cDNA data, hence cDNA_Cupcake.



## How to use the scripts

The simplest way to use the script is to simply clone the GitHub repository, then add the GitHub repo path to your `$PATH` variable. The scripts are organized into different sub-directories (ex: `sequence/`, `rarefaction/` etc) so you will have to add them individually.

```
git clone https://github.com/Magdoll/cDNA_Cupcake.git
export PATH=$PATH:<path_to_Cupcake>/sequence/
export PATH=$PATH:<path_to_Cupcake>/rarefaction/
```

And so on...

The only exception is [Cupcake ToFU](https://github.com/Magdoll/cDNA_Cupcake/wiki/Cupcake-ToFU%3A-supporting-scripts-for-Iso-Seq-after-clustering-step), which does require compiling and installation.


## Basic Nucleotide Assumption

All the scripts assume that the input/output sequences consist only of: A, T, C, G.

Other nucleotides such as `N`, `U`, `R`, might cause incorrect behavior.  Use at own risk.

## Current list of maintained scripts

### Annotation and Rarefaction
* `parse_matchAnnot.py`: Parse matchAnnot results into summary format.
* `make_file_for_subsampling_from_collapsed.py`: Prepare file for running subsampling (rarefaction curve).
* `subsample.py`: Running subsamping. Results can be plotted with Excel graphics and R, etc.

See [[Annotation and Rarefaction Wiki]] for usage details.

### Targeted Iso-Seq Analysis

* `calc_probe_hit_from_sam.py`: calculate on-target rate based on FL read alignment + probe BED file.

See [Targeted Iso-Seq Wiki](https://github.com/Magdoll/cDNA_Cupcake/wiki/Targeted-Iso-Seq-QC-Wiki) for usage details.

### Sequence Manipulation
* `get_seq_stats.py`: Summarize length distribution of a FASTA/FASTQ file.
* `rev_comp.py`: Reverse complement a sequence from command line.
* `fa2fq.py` and `fq2fa.py`: Convert between FASTA and FASTQ format.
* `sort_fasta_by_len.py`: sort fasta file by length (increasing or decreasing).
* `get_seqs_from_list.py`: extract list of sequences given a fasta file and a list of IDs.
* `err_correct_w_genome.py`: generate fasta sequences given genome and SAM file.
* `calc_expected_accuracy_from_fastq.py`: calculate expected accuracy from FASTQ file. Can be used to calculate expected accuracies in Quiver/Arrow-polished low-quality isoform sequences.
* `sam_to_bam.py`: quick script to run SAM to BAM conversion. Assumes `samtools` is installed.
* `sam_to_gff3.py`: use BCBio and BioPython to convert SAM file into GFF3 format.
* `group_ORF_sequences.py`: group identical ORF sequences from different isoforms.

See [[Sequence Manipulation Wiki]] for usage details.

### Sequence Simulation
* `simulate.py`: Simulate error in sequences.

See [[Sequence Simulation Wiki]] for usage details.

### Cupcake ToFU: supporting scripts for Iso Seq after clustering step

* `collapse_isoforms_by_sam.py`: Collapse HQ isoform results to unique isoforms (based on genome alignment).
* `get_abundance_post_collapse.py`: Obtain count information post collapse to unique isoforms.
* `filter_by_count.py`: Filter collapse result by FL count information.
* `filter_away_subset.py`: Filter away 5' degraded isoforms.
* `chain_samples.py`: Chaining together multiple samples.
* `fusion_finder.py`: Finding fusion genes.
* `summarize_sample_GFF_junctions.py`: Summarizing splice junctions over multiple samples
* `scrub_sample_GFF_junctions.py`: Scrubbing splice junctions over multiple samples

See [[Cupcake ToFU: supporting scripts for Iso Seq after clustering step]] for usage details.

See [[Summarizing and Scrubbing Splice Junctions Across Samples]] for summarizing and scrubbing splice junction from multiple samples.


## List of Other Useful Tools


A list of useful tools that complements Cupcake:

* [gffread/gffcompare](http://ccb.jhu.edu/software/stringtie/gff.shtml): Convert between GFF/GTF, extract sequences. Combine, merge, compare, annotate between different GFFs.