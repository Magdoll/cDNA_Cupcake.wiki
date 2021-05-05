# What is MAGPhase?

MAGPhase is an extension of the IsoPhase workflow. It is specifically designed to phase HiFi read alignments on metagenome-assembled genomes (MAG) in order to identify SNP haplotypes. Leveraging the accuracy and length of HiFi reads, this workflow generates a set of high confidence variant sites and then identifies their physical linkage on HiFi read pileups. 

# Quick start:

[Install cDNA_Cupcake.](https://github.com/Magdoll/cDNA_Cupcake/wiki/Cupcake:-supporting-scripts-for-Iso-Seq-after-clustering-step) Align HiFi reads to a fasta file of your MAG using [minimap2](https://github.com/lh3/minimap2) or an equivalent alignment program. Make sure that the alignments are in BAM format.

```bash
minimap2 -ax asm20 mag_reference.fasta hifi_reads.ccs.fasta | samtools sort -T temp -o mag_aligned.ccs.bam -
```

Next, create a BED file of target regions to phase in your MAG reference. The following is a suggestion for small (< 2 Mbp) MAGs that have little variation in your dataset.

```bash
samtools faidx mag_reference.fasta

# Produces a BED file that spans all contigs of the MAG
perl -lane 'print "$F[0]\t1\t$F[1]";' < mag_reference.fasta.fai > mag_reference.coords.bed
```

Finally, run the mag_phaser.py script using Python 3.7+.

```bash
python cDNA_Cupcake/phasing/mag_phaser.py -a mag_reference.fasta -b mag_aligned.ccs.bam -g mag_reference.coords.bed -o mag_phaser_output_prefix
```
---

# Requirements

* Python 3.7+
* [Samtools](http://www.htslib.org/)
* [Installation of cDNA_Cupcake](https://github.com/Magdoll/cDNA_Cupcake/wiki/Cupcake:-supporting-scripts-for-Iso-Seq-after-clustering-step)
* [Minimap2](https://github.com/lh3/minimap2) (optional. Just for alignment of HiFi reads)

# Input Files

MAGPhase requires three distinct input files in order to phase SNP haplotypes in MAGs. Here is a list of those files (with further descriptions below):

* The assembled MAG fasta file
* A BAM file of CCS read alignments to the MAG
* A BED file indicating which regions of the MAG you would like to phase (exclusion of regions means that they will not be phased!)

### MAG Fasta file 

This should ideally be your assembled MAG sequence, or the entire metagenome assembly. It is preferred that you index the fasta file using the `samtools faidx` command before starting.

### BAM file of CCS read alignments

These alignments should be in coordinate-sort order (using `samtools sort`, preferrably) and the BAM files should be indexed with `samtools index`. 

### BED file of coordinates

This is the only input file that can be significantly modified to impact run performance and phasing length. MAGPhase will exclusively call SNPs on reads that span the input coordinate regions, so you can feasibly limit or expand the scope of MAGPhase by modifying the coordinates in this file. 

We recommend the use of single copy gene (SCG) region coordinates for each individual MAG to start, as this gives a good approximation of the potential heterogeneity of the haplotype lineages within your MAG. If you find good resolution of SNP haplotypes (or receive a "NO_SNPS_FOUND" file, indicating that there were no suitable SNPs), you can expand the BED file coordinates to try to recover any potential variants. Additionally, if you find that there is too much heterogeneity in the alignments of HiFi reads to your MAG, you can remove specific regions to improve runtime performance. Note that such excessive heterogeneity may indicate potential collapsed assemblies within your MAGs!

# Output Files

MAGPhase produces four possible output files with different suffixes. Almost all files are tab delimited text files and have descriptive headers on the first text line. Please note that all four potential output files will not be present in all runs based on the conditions enumerated below:

| File  | Description |
| :---- | :----- |
| <outputprefix>.NO_SNPS_FOUND | **Only present when no SNPs were identified!** Indicates that this MAG has no identifiable SNP variants suitable for haplotyping |
| <outputprefix>.human_readable_by_hap.txt | Each identified SNP haplotype is listed on each line, along with average variant read counts (count) that support the entire haplotype |
| <outputprefix>.human_readable_by_pos.txt | Provides exact variant allele counts (count) and zero-based genomic coordinates (contig, pos) for each variant site within the haplotype (indicated by the "varIdx" column) in descending order. |
| <outputprefix.human_readable_by_read.txt | Lists all reads and their correspondence to identified haplotypes. Very useful for color-coding reads in viewers such as [IGV](http://software.broadinstitute.org/software/igv/home) |

If a MAG assembly has the "NO_SNPS_FOUND" file prefix, then all other files will be empty as there will be no SNPs to phase! If so, then there were insufficient depths of coverage for variant alleles in the alignment file to distinguish between likely true variant sites and noise due to read errors.

Haplotype strings listed in the *_by_hap* and *_by_pos* files show the exact order of variant or reference alleles present in the haplotype sequence. If there are question marks ("?") in the haplotype, then imputation was unable to resolve the variant position at that site. One ambiguous site ("?") tends to propagate to the ends of the haplotype string (e.g. "????AGGAGT", as opposed to "AGAG?GGTGC") and this is likely due to the prevalence of misaligned or chimeric reads spanning the genomic region. 

# Visualizing output

One of the strengths of the MAGPhase algorithm with HiFi read alignments is the ability to validate variant calls visually. To help facilitate this, we have included a tool to add new read group IDs to haplotype specific reads so that they can be differentially colored in read alignment tools. This script is a stand-alone python script in the [**phasing/utils**](https://github.com/Magdoll/cDNA_Cupcake/blob/master/phasing/utils/paint_bam_post_phaser.py) subfolder of this repository. 

Here is an example of how to run this script:

```bash
python3 cDNA_Cupcake/phasing/utils/paint_bam_post_phaser.py input.bam output.bam magphase.human_readable_by_read.txt -c chromosome -s 1000 -e 2000
```

All arguments are required, and the output BAM file will contain reads with new read group IDs that correspond to the MAGPhase haplotype strings to which they belong. To enable quick processing of BAM files that are specific to IGV, we limit the coordinates of read group remapping using the "-c", "-s" and "-e" arguments. Please specify coordinates that you predict will correspond to your IGV or visualization tool windows (you can derive these from the "_by_pos" files if needed).