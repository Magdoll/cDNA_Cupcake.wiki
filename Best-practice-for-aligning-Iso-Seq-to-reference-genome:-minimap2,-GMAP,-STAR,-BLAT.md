Last Updated: 01/19/2018

**IMPORTANT:** This page is constantly updated given the constant improvements of splice aligners, please check back often.

Currently, we recommend minimap2 for mapping Iso-Seq data to a reference genome. This includes full-length CCS reads (`isoseq_flnc.fasta`) which generally have 90-100% accuracy and high-quality isoforms (`hq_isoforms.fastq`) which have >= 99% accuracy. Our second recommendation would be GMAP or STAR, which sometimes have better alignments but is much slower. We recommend using BLAT only for quick checks especially in the case of using it in the UCSC genome browser.


***
* <a href="#refminimap">Using minimap2 to align reads to a genome</a>
* <a href="#refgmap">Using GMAP to align reads to a genome</a>
* <a href="#refstar">Using STAR to align reads to a genome</a>
* <a href="#refblat">Less Recommended: Using BLAT to align reads to a genome</a>
* <a href="#samtobam">Converting mapped SAM to BAM</a>
* <a href="#compare">Compare minimap2 to GMAP</a>
***




<a name="refminimap2"/>

## Using minimap2 to align reads to a genome

[minimap2](https://github.com/lh3/minimap2) supports both spliced and unspliced mapping to a reference genome. 

NOTE: please use version 2.7 and above so it will support the `--secondary=no` option.

A usage example would be:
```
minimap2 -t 30 -ax splice -uf --secondary=no [--splice-flank=no -C5] \
   hg38.fasta hq_isoforms.fasta \
   > hq_isoforms.fasta.sam \
  2> hq_isoforms.fasta.sam.log
```

which would use 30 CPUs, spliced alignment, SAM output, and trust the orientation of the provided sequence (since Iso-Seq data is already orientated using primers and polyA tails). The `--secondary=no` option means only the best alignment will be output, which is required for [running the Cupcake `collapse_isoforms_by_sam.py` script later](https://github.com/Magdoll/cDNA_Cupcake/wiki/Cupcake-ToFU:-supporting-scripts-for-Iso-Seq-after-clustering-step).

For organisms that may use non-canonical GT/AG splice junctions, consider using `--splice-flank=no -C5`. See this [minimap2 GitHub issue:99](https://github.com/lh3/minimap2/issues/99) for more explanation.

minimap2 supports both an un-indexed reference fasta (ex: `hg38.fasta`) or you can prebuilt an index to speed up alignment:

```
minimap2 -d hg38.mmi hg38.fasta
```

Note that strand is encoded using the FLAG field (see [minimap2 issue:88](https://github.com/lh3/minimap2/issues/88)) which is already properly handled by the [Cupcake collapse_isoforms_by_sam.py script](https://github.com/Magdoll/cDNA_Cupcake/wiki/Cupcake-ToFU:-supporting-scripts-for-Iso-Seq-after-clustering-step).


<a name="refgmap"/>

## Using GMAP to align reads to a genome

[GMAP](http://research-pub.gene.com/gmap/) supports spliced alignments to a reference genome. The reference genome must already be indexed.

```
gmap -D ~/share/gmap_db_new/ -d hg38 -f samse -n 0 -t 16 \
  hq_isoforms.fasta > hq_isoforms.fasta.sam \
  2> hq_isoforms.fasta.sam.log

```

where `~/share/gmap_db_new` is where the GMAP databases are and `hg38` is the database name. Read the [GMAP README](http://research-pub.gene.com/gmap/src/README) for how to use GMAP. 

I like to dump the GMAP output into a log file, since it contains a list of unmapped sequence IDs. For example, the last line of the SAM log is:

```
Processed 2 queries in XXXX seconds (XXXX queries/sec)
```

If you did not see the "Processed...in...seconds" on the last line, GMAP did not complete properly and may have crashed.

It is recommended to follow up with the [Cupcake collapse_isoforms_by_sam.py script](https://github.com/Magdoll/cDNA_Cupcake/wiki/Cupcake-ToFU:-supporting-scripts-for-Iso-Seq-after-clustering-step) to filter out low quality alignments and obtain non-redundant genes and transcript isoforms.

<a name="refstar"/>

## Using STAR to align reads to a genome

The default STAR parameters do not work well for PacBio. We have recently done some in-house testing and recommend using the [latest STAR from GitHub and using some modified parameters](https://github.com/PacificBiosciences/cDNA_primer/wiki/Bioinfx-study:-Optimizing-STAR-aligner-for-Iso-Seq-data). 

It is recommended to follow up with the [Cupcake collapse_isoforms_by_sam.py script](https://github.com/Magdoll/cDNA_Cupcake/wiki/Cupcake-ToFU:-supporting-scripts-for-Iso-Seq-after-clustering-step) to filter out low quality alignments and obtain non-redundant genes and transcript isoforms.


<a name="refblat"/>

## Less Recommended: Using BLAT to align reads to a genome

While [BLAT](http://genome.ucsc.edu/cgi-bin/hgBlat?command=start) is not really designed to align spliced transcripts to the genome, its speed and immediate visualization through the UCSC genome browser make it a useful tool for hands-on inspection.




<a name="samtobam"/>

## Converting SAM to BAM 

You can convert the SAM file to BAM file using [SAMtools](http://samtools.sourceforge.net/):

```
samtools view -bS hq_isoforms.fasta.sam > hq_isoforms.fasta.bam
samtools sort hq_isoforms.fasta.bam > hq_isoforms.fasta.sorted.bam
samtools index hq_isoforms.fasta.sorted.bam
```

This creates the BAM file and the index, both of which are needed for importing into visualization tools.

The .bam/.bam.bai tracks can be added to UCSC genome browser following [these instructions](http://genome.ucsc.edu/goldenPath/help/bam.html). 


<a name="compare"/>

## Compare minimap2 to GMAP

Data: 17256 high-quality isoform sequences from a human UHRR sample spiked in with [Lexogen SIRV synthetic RNA](https://www.lexogen.com/sirvs/). You may [download the dataset here](https://www.dropbox.com/sh/dsd7e3ubo5devvv/AADdapeiM6avskEjqb-vAkJGa?dl=0).

minimap2 command:
```
minimap2 -t 12 -ax splice -uf --secondary=no hg38.mmi hq_isoforms.fastq
```

GMAP command:
```
gmap -d hg38 -f samse -n 0 -t 12 -z sense_force hq_isoforms.fastq
```

In terms of runtime, minimap2 was faster than GMAP.

| Stats/Aligner | minimap2  | GMAP  |
| ------------- |:---------:| -----:|
| Runtime      | 90 sec | 201 sec |


The aligned HQ isoforms were then collapsed using the [`collapse_isoforms_by_sam.py` script](https://github.com/Magdoll/cDNA_Cupcake/wiki/Cupcake-ToFU:-supporting-scripts-for-Iso-Seq-after-clustering-step) and the resulting unique transcripts were then re-aligned and compared against Gencode v25 annotation using [matchAnnot](https://github.com/TomSkelly/MatchAnnot). score=5 means perfect match to a Gencode annotation. score=3 means minor internal junctions differences against a reference. score=2 means potential novel isoforms. score=0 means novel genes.


| Stats/Aligner | minimap2  | GMAP  |
| ------------- |:---------:| -----:|
| Unique transcripts (unique.rep.fq) | 11856  | 11678 |
| score=5 (perfect match)      | 8450      | 8867     |
| score=3 (minor junction difference)      | 968      | 654     |
| score=2 (novel isoform)    | 1939     | 1904   |
| score=0 (novel gene)      | 201      | 202    |


