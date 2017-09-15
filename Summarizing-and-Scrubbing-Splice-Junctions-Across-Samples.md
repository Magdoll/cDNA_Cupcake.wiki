Last Updated: 09/14/2017

This tutorial describes two scripts:

* <a href="#summarize">Summarizing splice junctions over multiple samples</a>
* <a href="#scrube">Scrubbng splice junctions over multiple samples</a>

If you are chaining large number of samples, it would be a good idea to run through this tutorial and clean up the splice junctions before running `chain_samples.py`.

Sample test data can be found in the [cupcake/test_data/scrubbing](https://github.com/Magdoll/cDNA_Cupcake/tree/master/cupcake/test_data/scrubbing) directory.


***

### Prerequisite

* Cupcake (must have it compiled and installed)
* BioPython
* numpy 
* [scikit-learn](http://scikit-learn.org/) (do `pip install scikit-learn`)

If you are already using [ToFU2](https://github.com/PacificBiosciences/IsoSeq_SA3nUP/wiki/%5BBeta%5D-ToFU2:-running-and-installing-ToFU2), you will already have Cupcake, BioPython, numpy installed.

Otherwise, you can [install just Cupcake following this tutorial](https://github.com/Magdoll/cDNA_Cupcake/wiki/Cupcake-ToFU%3A-supporting-scripts-for-Iso-Seq-after-clustering-step). 

### How to run

You will prepare a `summarize.config` as below:

```
SAMPLE=sample1;sample1/
SAMPLE=sample2;sample2/
SAMPLE=sample3;sample3/

GFF_FILENAME=original.gff
GENOME_FILENAME=hg38.fa
JUNCTION_FILENAME=gencode.v25.junctions.bed
```

`GENOME_FILENAME` and `JUNCTION_FILENAME` are optional. The junction file must follow the [TopHad junction.bed format](http://ccb.jhu.edu/software/tophat/manual.shtml) which is:

```
<chrom> <left> <right> <+/->
```

left and right are 0-based coordinates, and specify the last character of the left sequenced to be spliced to the first character of the right sequence, inclusive. That is, the last and the first positions of the flanking exons.

Be extra careful about the coordinates! Note that the junction.bed file is expected to be in 0-based coordinates for both the left and the right. However, the report script generates [BED output using 0-based left and 1-based right](http://genome.ucsc.edu/FAQ/FAQformat#format1) because that is the standard BED format expected by UCSC and IGV browsers.

I'm providing the [Gencode v25 junction.bed](https://www.dropbox.com/s/8pmmosmf2iv5smg/gencode.v25.junctions.bed?dl=0) here for convenience.

The script `summarize_sample_GFF_junctions.py` has the usage below:

```
usage: summarize_sample_GFF_junctions.py [-h] config output_prefix
```

To run the report, 

```
python summarize_sample_GFF_junctions.py summarize.config test
```

There are two output files, `test.junction_detail.txt` which shows the detail of every junction observed. Note that here the junction is 0-based left, 0-based right:

```
chr left    right   strand  num_transcript  num_sample  genome  annotation  label
chr1    1020372 1022200 +   1   1   GT-AG   Y   chr1_+_0
chr1    1022461 1035276 +   1   1   GT-AG   Y   chr1_+_1
chr1    1035323 1040664 +   1   1   GT-AG   Y   chr1_+_2
chr1    1040879 1041172 +   1   1   GT-AG   Y   chr1_+_3
chr1    1041396 1041477 +   1   1   GT-AG   Y   chr1_+_4
chr1    1041701 1041955 +   1   1   GT-AG   Y   chr1_+_5
```

The second file `test.junction.bed`, however, uses 0-based left and 1-based right, because [that is what IGV expects](https://software.broadinstitute.org/software/igv/splice_junctions).

```
track name=junctions description="test" useScore=1
chr1    1020372 1022201 test    1   +
chr1    1022461 1035277 test    1   +
chr1    1035323 1040665 test    1   +
chr1    1040879 1041173 test    1   +
chr1    1041396 1041478 test    1   +
```
