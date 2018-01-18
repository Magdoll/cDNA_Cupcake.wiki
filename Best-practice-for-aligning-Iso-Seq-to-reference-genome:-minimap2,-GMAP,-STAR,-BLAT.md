Last Updated: 01/08/2018

**IMPORTANT:** This page is constantly updated given the constant improvements of splice aligners, please check back often.

Currently, we recommend minimap2 for mapping Iso-Seq data to a reference genome. This includes full-length CCS reads (`isoseq_flnc.fasta`) which generally have 90-100% accuracy and high-quality isoforms (`hq_isoforms.fastq`) which have >= 99% accuracy. Our second recommendation would be GMAP or STAR. We recommend using BLAT only for quick checks especially in the case of using it in the UCSC genome browser.


***
* <a href="#refminimap>Using minimap2 to align reads to a genome</a>
* <a href="#refgmap">Using GMAP to align reads to a genome</a>
* <a href="#refstar">Using STAR to align reads to a genome</a>
* <a href="#refblat">Less Recommended: Using BLAT to align reads to a genome</a>
***

<a name="refminimap2"/>

## Using minimap2 to align reads to a genome

[minimap2](https://github.com/lh3/minimap2) supports both spliced and unspliced mapping to a reference genome. 

A usage example would be:
```
minimap2 -t 30 -ax splice -uf -N 0 hg38.fasta hq_isoforms.fasta > hq_isoforms.fasta.sam 
```

which would use 30 CPUs, spliced alignment, SAM output, and trust the orientation of the provided sequence (since Iso-Seq data is already orientated using primers and polyA tails). The `-N 0` option means only the best alignment will be output, which is required for [running the Cupcake `collapse_isoforms_by_sam.py` script later](https://github.com/Magdoll/cDNA_Cupcake/wiki/Cupcake-ToFU:-supporting-scripts-for-Iso-Seq-after-clustering-step).

minimap2 supports both an unindex reference fasta (ex: `hg38.fasta`) or you can prebuilt an index to speed up alignment:

```
minimap2 -d hg38.mmi hg38.fasta
```

Note that strand is encoded using the FLAG field (see [minimap2 issue:88](https://github.com/lh3/minimap2/issues/88)) which is already properly handled by the [Cupcake collapse_isoforms_by_sam.py script](https://github.com/Magdoll/cDNA_Cupcake/wiki/Cupcake-ToFU:-supporting-scripts-for-Iso-Seq-after-clustering-step).


<a name="refgmap"/>

## Using GMAP to align reads to a genome

[GMAP](http://research-pub.gene.com/gmap/) supports spliced alignments to a reference genome. The reference genome must already be indexed.

```
gmap -D ~/share/gmap_db_new/ -d hg19 -f samse -n 0 -t 16 \

```

where `~/share/gmap_db_new` is where the GMAP databases are and `hg19` is the database name. Read the [GMAP README](http://research-pub.gene.com/gmap/src/README) for how to use GMAP. If you have SMRT Portal, GMAP indices for common reference genomes are likely already in the ``references/`` folder; tracking it down can save you significant build time.

I like to dump the GMAP output into a log file, since it contains a list of unmapped sequence IDs. For example, the last line of the SAM log is:

```
Processed 2 queries in XXXX seconds (XXXX queries/sec)
```

If you did not see the "Processed...in...seconds" on the last line, GMAP did not complete properly and may have crashed.

If there are any unmapped files, they are listed in the log messages. For example:

```
No paths found for m140105_123416_42141_c100580502550000001823087304021427_s1_p0/161770/53_4404_CCS
No paths found for m140105_123416_42141_c100580502550000001823087304021427_s1_p0/162321/4436_74_CCS
No paths found for m140105_123416_42141_c100580502550000001823087304021427_s1_p0/157876/39_4028_CCS
No paths found for m140105_123416_42141_c100580502550000001823087304021427_s1_p0/161412/30_4622_CCS
No paths found for m140105_123416_42141_c100580502550000001823087304021427_s1_p0/159462/29_3728_CCS
```


Before rushing to import the SAM/BAM files for visualization, we recommend one more step: Filtering out GMAP alignments that did not fully align the read. For example, we can filter out all GMAP alignments that have less than 90% of the read aligned or less than 80% identity. Then, convert the SAM file to BAM file using [SAMtools](http://samtools.sourceforge.net/):

```
samtools view -bS Tyson_human_brain_2to3k.2seqs.fa.sam > Tyson_human_brain_2to3k.2seqs.fa.bam
samtools sort Tyson_human_brain_2to3k.2seqs.fa.bam Tyson_human_brain_2to3k.2seqs.fa
samtools index Tyson_human_brain_2to3k.2seqs.fa.bam
```

This creates the BAM file and the index, both of which are needed for importing into visualization tools.

The .bam/.bam.bai tracks can be added to UCSC genome browser following [these instructions](http://genome.ucsc.edu/goldenPath/help/bam.html). 


<a name="refstar"/>
## Example 2: Using STAR to align reads to a genome

The default STAR parameters do not work well for PacBio. We have recently done some in-house testing and recommend using the [latest STAR from GitHub and using some modified parameters](https://github.com/PacificBiosciences/cDNA_primer/wiki/Bioinfx-study:-Optimizing-STAR-aligner-for-Iso-Seq-data). 

The in-house testing also found that STAR has a higher specificity than GMAP and would have less false positives (what appears to be novel isoforms when they are just alignment artifacts). Therefore, we highly recommend users try out STAR!


<a name="refblat"/>
## Less Recommended: Using BLAT to align reads to a genome
While [BLAT](http://genome.ucsc.edu/cgi-bin/hgBlat?command=start) is not really designed to align spliced transcripts to the genome (**I don't recommend it for detailed analyses**), its speed and immediate visualization through the UCSC genome browser makes it a useful tool for hands-on inspection.

Here, I randomly select the the first two reads from the [sample FASTA file](https://dl.dropboxusercontent.com/u/47842021/wiki_transcriptome/Tyson_human_brain_3to6k.29seqs.fa) and run BLAT through the UCSC genome browser website:

The two reads have the IDs:

```
>m140220_110624_42141_c100633500150000001823121009121491_s1_p0/654/2900_66_CCS strand=-;fiveseen=1;polyAseen=1;threeseen=1;fiveend=30;polyAend=2864;threeend=2888;primer=1;chimera=0
>m140220_110624_42141_c100633500150000001823121009121491_s1_p0/667/3194_55_CCS strand=-;fiveseen=1;polyAseen=1;threeseen=1;fiveend=31;polyAend=3170;threeend=3196;primer=1;chimera=0
```

I copy and paste the sequences into BLAT and search against the genome "hg19". 

The hits results page show that both reads are fully aligned to the genome, with accuracies of 97% and 94%.

![](https://dl.dropboxusercontent.com/u/47842021/wiki_transcriptome/screenshots/Screenshot%202014-10-14%2011.21.49.png)

Clicking the "details" link displays the alignment detail:

![BLAT_alignment](https://dl.dropboxusercontent.com/u/47842021/wiki_transcriptome/screenshots/Screenshot%202014-10-14%2011.22.23.png)

Blue indicates a match, light blue a mismatch, and black an insertion w.r.t the genome. Since ReadsOfInsert usually already have decent accuracy, the alignment is quite good here.

Going back to the previous page and clicking the "browser" link:

![BLAT browser](https://dl.dropboxusercontent.com/u/47842021/wiki_transcriptome/screenshots/Screenshot%202014-10-14%2011.23.08.png)

Both reads map to known transcripts. 


<a name="refblasr"/>
## Example 3: Using BLASR to align reads to known transcripts

Because BLASR is not a splice-aware aligner, it should **only** be used to align transcript sequences to transcript sequences, and **not** transcript sequences to reference genomes.

Suppose I just want to align the two test sequences against the [Gencode 19 dataset](http://www.gencodegenes.org/releases/19.html):


```
blasr Tyson_human_brain_2to3k.2seqs.fa gencode.v19.pc_transcripts.fa \
-nproc 24 -sam -out test.sam
```

Note (2017-03): "In release v5.1 of BLASR, command-line options will use the 
single dash/double dash convention" - replace '-nproc' by '--nproc', '-out' by '--out', and '-sam' by '--sam'

Note (2017-03): "Starting from version 5.2 --sam is no longer supported
               Use --bam, then translate from .bam to .sam"

REM (2017-03): This command will also fail with --bam as the input is not in PB BAM format but in fasta. Does anyone have a replacement command for blasr??

You can then load the SAM file into [Integrative Genomics Viewer (IGV)](http://www.broadinstitute.org/igv/) for visualization.

BLASR also has a command option that outputs alignments in human-readable format. Use the ``-m 0`` option:

```
blasr Tyson_human_brain_2to3k.2seqs.fa gencode.v19.pc_transcripts.fa \
-nproc 24 -m 0 > match.BLASR.txt
```
and you can open up [match.BLASR.txt](https://dl.dropboxusercontent.com/u/47842021/wiki_transcriptome/sample_data_MCF7/match.BLASR.txt) in any text reader.

<a name="get"/>
##References and Download Links##

###BLAT
* [Website](http://genome.ucsc.edu/cgi-bin/hgBlat?hgsid=333886377&command=start)
* The standalone executable is available for free to academic users.

###BLASR
* Not splice-aware. Use to align to transcript sequences.
* BLASR comes with SMRT Portal.
* [GitHub repository](https://github.com/PacificBiosciences/BLASR)
* Publication: [Chaisson and Tesler, "Mapping single molecule sequencing reads using basic local alignment with successive refinement (BLASR): application and theory", BMC Bioinformatics, 2011](http://www.biomedcentral.com/1471-2105/13/238)


<a name="gmap_news"/>
###GMAP
* Splice-aware. Use to align to genomes.
* We recommend either using the SMRT Pipe version or the [latest GMAP version from the official website]([http://research-pub.gene.com/gmap/). Earlier versions of GMAP, particularly those preceding 2014, were not tuned for PacBio's read length and error profiles.

<a name="star"/>
###STAR
* Splice-aware. Use to align to genomes.
* Download from [here](https://github.com/alexdobin/STAR/releases)
* Need special parameters for PacBio. Please see the <a href="#refstar">section above</a>.

