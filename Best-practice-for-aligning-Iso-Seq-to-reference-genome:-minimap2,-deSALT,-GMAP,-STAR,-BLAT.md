Last Updated: 07/29/2019

**IMPORTANT:** This page is constantly updated given the constant improvements of splice aligners, please check back often.

Currently, we recommend minimap2 for mapping Iso-Seq data to a reference genome. This includes full-length CCS reads (`isoseq_flnc.fasta`) which generally have 90-100% accuracy and high-quality isoforms (`hq_isoforms.fastq`) which have >= 99% accuracy. Our second recommendation would be GMAP, which sometimes has better alignments but is much slower. We recommend using BLAT only for quick checks especially in the case of using it in the UCSC genome browser.


***
* <a href="#minimap">Using minimap2 to align reads to a genome</a>
* <a href="#desalt">Using deSALT to align reads to a genome</a>
* <a href="#refgmap">Using GMAP to align reads to a genome</a>
* <a href="#refstar">Using STAR to align reads to a genome</a>
* <a href="#refblat">Less Recommended: Using BLAT to align reads to a genome</a>
* <a href="#samtobam">Converting mapped SAM to BAM</a>

***




<a name="minimap"/>

## Using minimap2 to align reads to a genome

[minimap2](https://github.com/lh3/minimap2) supports both spliced and unspliced mapping to a reference genome. 

NOTE: please use version 2.9 and above so it will support the `--secondary=no` option.

A usage example would be:
```
minimap2 -t 30 -ax splice -uf --secondary=no -C5 -O6,24 -B4 \
   hg38.fasta hq_isoforms.fasta \
   > hq_isoforms.fasta.sam \
  2> hq_isoforms.fasta.sam.log
```

which would use 30 CPUs, spliced alignment, SAM output, and trust the orientation of the provided sequence (since Iso-Seq data is already orientated using primers and polyA tails). The `--secondary=no` option means only the best alignment will be output, which is required for [running the Cupcake `collapse_isoforms_by_sam.py` script later](https://github.com/Magdoll/cDNA_Cupcake/wiki/Cupcake-ToFU:-supporting-scripts-for-Iso-Seq-after-clustering-step).

For organisms that may use non-canonical GT/AG splice junctions, consider using `-C5` or `--splice-flank=no -C5`. See this [minimap2 GitHub issue:99](https://github.com/lh3/minimap2/issues/99) for more explanation.

We recently tested adding parameters `-O6,24 -B4` and found that it could align more known exons in human test data, hence we recommend using that as well.

minimap2 supports both an un-indexed reference fasta (ex: `hg38.fasta`) or you can prebuilt an index to speed up alignment:

```
minimap2 -d hg38.mmi hg38.fasta
```

Note that the strand is encoded using the FLAG field (see [minimap2 issue:88](https://github.com/lh3/minimap2/issues/88)) which is already properly handled by the [Cupcake collapse_isoforms_by_sam.py script](https://github.com/Magdoll/cDNA_Cupcake/wiki/Cupcake-ToFU:-supporting-scripts-for-Iso-Seq-after-clustering-step).


<a name="desalt"/>

## Using deSALT to align reads to a genome

[deSALT](https://github.com/hitbc/deSALT) ([preprint](https://www.biorxiv.org/content/10.1101/612176v2)) uses similar concepts to minimap2 and is also an ultra-fast spliced aligner made for long read transcriptome data. Based on preliminary testing, it performs slightly better than minimap2 at mapping very short (10-50 bp) exons in test human dataset.

An example deSALT command usage is:

```
deSALT index hg38_noalt.fa hg38_noalt.deSALT.index
deSALT aln hg38_noalt.deSALT.index/ flnc.fasta -t 30 -x ccs -o flnc.fasta.sam
```

Note that deSALT is a relatively new aligner (released Apr 2019) and we expect the parameters and performances to change frequently. Please always refer to deSALT's GitHub repo for latest versions and recommendations.


<a name="refgmap"/>

## Using GMAP to align reads to a genome

[GMAP](http://research-pub.gene.com/gmap/) supports spliced alignments to a reference genome. The reference genome must already be indexed. Please use version 2018-03-20 or later!

```
gmap -D ~/share/gmap_db_new/ -d hg38 -f samse -n 0 -t 16 \
  --cross-species --max-intronlength-ends 200000 -z sense_force
  hq_isoforms.fasta > hq_isoforms.fasta.sam \
  2> hq_isoforms.fasta.sam.log

```

where `~/share/gmap_db_new` is where the GMAP databases are and `hg38` is the database name. Read the [GMAP README](http://research-pub.gene.com/gmap/src/README) for how to use GMAP. 

I like to dump the GMAP output into a log file, since it contains a list of unmapped sequence IDs. For example, the last line of the SAM log is:

```
Processed 2 queries in XXXX seconds (XXXX queries/sec)
```

If you did not see the "Processed...in...seconds" on the last line, GMAP did not complete properly and may have crashed.

It is recommended to follow up with the [Cupcake collapse_isoforms_by_sam.py script](https://github.com/Magdoll/cDNA_Cupcake/wiki/Cupcake-ToFU:-supporting-scripts-for-Iso-Seq-after-clustering-step) to filter out low-quality alignments and obtain non-redundant genes and transcript isoforms.

<a name="refstar"/>

## Using STAR to align reads to a genome

The default STAR parameters do not work well for PacBio. We currently use:

```
STARlong --runMode alignReads \
  --readNameSeparator space \
  --outFilterMultimapScoreRange 1 \
  --outFilterMismatchNmax 2000 \
  --winAnchorMultimapNmax 200 \
  --scoreGapNoncan -20 \
  --scoreGapGCAG -4 \
  --scoreGapATAC -8 \
  --scoreDelBase -1 \
  --scoreDelOpen -1 \
  --scoreInsOpen -1 \
  --scoreInsBase -1 \
  --seedSearchLmax 30 \
  --seedSearchStartLmax 50 \
  --seedPerReadNmax 100000 \
  --seedPerWindowNmax 1000 \
  --alignTranscriptsPerReadNmax 100000 \
  --alignTranscriptsPerWindowNmax 10000 \
  --alignEndsType Local 
```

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






