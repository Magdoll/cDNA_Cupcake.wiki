Last Updated: 07/11/2019


* <a href="#what">What is Cupcake ToFU?</a>
* <a href="#install">Installing Cupcake ToFU</a>

Using Cupcake ToFU scripts:

* <a href="#collapse">Collapse redundant isoforms (has genome)</a>
* <a href="#collapse1">Collapse redundant isoforms (no genome)</a>
* <a href="#count">Obtain associated count information</a>
* <a href="#barcode">Obtain associated count information by barcode</a>
* <a href="#countFL">Obtain associated count information if mapping FL reads</a>
* <a href="#filtercount">Filter collapse results by minimum FL count support</a>
* <a href="#filtersubset">Filter away 5' degraded isoforms</a>
* <a href="#chain">Chaining samples together</a>
* <a href="#fusion">Finding fusion genes</a>
* <a href="#sum">Summarizing junction and scrubbing junctions across multiple samples</a>

***

### Python Requirement
* BioPython
* bx-python
* <a href="#install">Installation of the Cupcake repository</a>

<a name="what"/>

### What is Cupcake ToFU?

Cupcake ToFU is a set of supporting scripts for processing Iso-Seq data that have gone through the CCS -> classify -> cluster process. The expected input is HQ (high-quality) isoform sequences, usually with the filename `hq_isoforms.fastq` or `all_quivered.hq.fastq`.

Cupcake ToFU is not Iso-Seq! If you have raw movie files and need access to Iso-Seq, please refer to the [Iso-Seq SA3 wiki](https://github.com/PacificBiosciences/IsoSeq_SA3nUP/wiki).


### Do you need SMRTAnalysis/SMRTLink to run Cupcake ToFU?

No! Cupcake ToFU is not Iso-Seq. It is a set of downstream supporting scripts. You will need to compile and install it, but it only requires other scripts in the same repository and BioPython.

#### What does Cupcake ToFU scripts do?

Understand that, after running through the Iso-Seq pipeline, you should now have the HQ isoform sequences. Each sequence is assumed to be 
* Full-length (as indicated by presence of cDNA primers)
* High-quality (predicted accuracy by default is >= 99%)
* Supported by 2 or more FL reads (unless you changed the default or are using older versions).

But it is possible that **some sequences represent identical/redundant isoforms**, so the number of sequences in `hq_isoforms.fastq` is not necessarily an accurate estimate of the number of unique isoforms. There are two main reasons for this:
* Clustering algorithm tradeoff between sensitivity and specificity. 
* Natural 5' degradation in RNA. 

So, the recommended next steps are:

1. <a href="https://github.com/Magdoll/cDNA_Cupcake/wiki/Best-practice-for-aligning-Iso-Seq-to-reference-genome:-minimap2,-GMAP,-STAR,-BLAT">Best practice for aligning Iso Seq to reference genome: minimap2, GMAP, STAR, BLAT</a>
2. <a href="#collapse">Collapse identical isoforms to obtain final set of unique, full-length, high-quality isoforms</a>
3. <a href="#filtercount">Obtain associated count information for each unique isoform</a>
4. [Robust ORF prediction using ANGEL](https://github.com/PacificBiosciences/ANGEL)
5. Fusion finding -- tutorial to come soon

Cupcake TOFU provides support for step (2), (3), and (5). 


***
 
<a name="install"/>

### Installing Cupcake ToFU

Unlike most of the other scripts in Cupcake (where you can just use it by directly copying the script or adding it to PYTHONPATH), using Cupcake ToFU does require installation. 

The prerequisite for installation is BioPython. You must already have BioPython installed. I also recommend using a Python distribution package like [Anaconda](https://www.continuum.io/why-anaconda) where you can maintain a clean install environment. 

Anaconda already comes with BioPython. If you already use [Cogent](https://github.com/Magdoll/Cogent) or [ANGEL](https://github.com/PacificBiosciences/ANGEL), you likely already have Anaconda already installed. Then installation Cupcake ToFU is like below:

```
# activate anaconda environment, here I assume it's called anaCogent
$ source activate anaCogent
(anaCogent)-bash-4.1$ git clone https://github.com/Magdoll/cDNA_Cupcake.git
(anaCogent)-bash-4.1$ cd cDNA_Cupcake
(anaCogent)-bash-4.1$ python setup.py build
(anaCogent)-bash-4.1$ python setup.py install
```

After installation is complete, confirm the Cupcake ToFU scripts are in your bin:

```
(anaCogent)etseng@mp1306-sge66:~/GitHub/cDNA_Cupcake$ which collapse_isoforms_by_sam.py 
~/anaconda2/envs/anaCogent/bin/collapse_isoforms_by_sam.py
```

I can see that the Cupcake ToFU script `collapse_isoforms_by_sam.py` is now properly put in the Anaconda env bin.


<a name="collapse"/>

## Collapse redundant isoforms (has genome)

The collapse script usage is:
```
usage: collapse_isoforms_by_sam.py [-h] [--input INPUT] [--fq] -s SAM -o
                                   PREFIX [-c MIN_ALN_COVERAGE]
                                   [-i MIN_ALN_IDENTITY]
                                   [--max_fuzzy_junction MAX_FUZZY_JUNCTION]
                                   [--flnc_coverage FLNC_COVERAGE]
                                   [--dun-merge-5-shorter]
```

Test data is available in the [cupcake/test_data](https://github.com/Magdoll/cDNA_Cupcake/tree/master/cupcake/test_data) subdirectory. The input we will need is [hq_isoforms.fastq](https://github.com/Magdoll/cDNA_Cupcake/blob/master/cupcake/test_data/hq_isoforms.fastq), which is the output from running Iso-Seq. 

I've already provided the aligned, sorted sam file [hq_isoforms.fastq.sorted.sam](https://github.com/Magdoll/cDNA_Cupcake/blob/master/cupcake/test_data/hq_isoforms.fastq.sorted.sam), but in case you want to try it for yourself, the minimap2 command is:

```
minimap2 -ax splice -t 30 -uf --secondary=no -C5 \
   hg38.fa hq_isoforms.fastq > hq_isoforms.fastq.sam

sort -k 3,3 -k 4,4n hq_isoforms.fastq.sam > hq_isoforms.fastq.sorted.sam
```

Now we can run the collapse script:
```
collapse_isoforms_by_sam.py --input hq_isoforms.fastq --fq \
   -s hq_isoforms.fastq.sorted.sam --dun-merge-5-shorter -o test
```

The output files are [test.collapsed.gff](https://github.com/Magdoll/cDNA_Cupcake/blob/master/cupcake/test_data/test.collapsed.gff), [test.collapsed.rep.fq](https://github.com/Magdoll/cDNA_Cupcake/blob/master/cupcake/test_data/test.collapsed.rep.fq), and [test.collapsed.group.txt](https://github.com/Magdoll/cDNA_Cupcake/blob/master/cupcake/test_data/test.collapsed.group.txt). 

There's also [test.ignored_ids.txt](https://github.com/Magdoll/cDNA_Cupcake/blob/master/cupcake/test_data/test.ignored_ids.txt), which shows us which sequences were ignored because they were unmapped or have too low coverage (you can change cutoff using `-c` option, default is 0.99), too low identity (`-i` option, default is 0.85). 

We can also look at [test.group.txt](https://github.com/Magdoll/cDNA_Cupcake/blob/master/cupcake/test_data/test.collapsed.group.txt) to see how much collapse/merging of identical isoforms there is. For example,

```
PB.11.1	i1_HQ_sample2fa9d6|c14115/f2p0/1786,i1_HQ_sample2fa9d6|c63/f4p1/1764,i1_HQ_sample2fa9d6|c10738/f3p0/1780,i1_HQ_sample2fa9d6|c16922/f13p0/1801,i1_HQ_sample2fa9d6|c17066/f4p2/1763,i1_HQ_sample2fa9d6|c17535/f3p1/1776,i1_HQ_sample2fa9d6|c33/f4p1/1764,i1_HQ_sample2fa9d6|c1232/f4p1/1820,i1_HQ_sample2fa9d6|c17518/f5p3/1805,i1_HQ_sample2fa9d6|c36/f4p0/1773,i1_HQ_sample2fa9d6|c19696/f2p1/1778,i1_HQ_sample2fa9d6|c2655/f2p1/1743,i1_HQ_sample2fa9d6|c4761/f2p0/1762,i1_HQ_sample2fa9d6|c6298/f2p0/1761,i1_HQ_sample2fa9d6|c8369/f2p1/1782,i1_HQ_sample2fa9d6|c17557/f3p2/1794,i1_HQ_sample2fa9d6|c16934/f4p3/1774
PB.11.2	i0_HQ_sample2fa9d6|c17773/f3p1/678,i0_HQ_sample2fa9d6|c17662/f2p0/783
```

shows that the unique isoform `PB.11.1` collapsed 17 identical isoforms, while `PB.11.2` collapsed two identical isoforms.

We can verify this redundancy and subsequent collapse by visualizing the uncollapsed input (`hq_isoforms.fastq.bam`) and collapse output (`test.collapsed.gff`) through IGV:

<a href="https://dl.dropboxusercontent.com/u/47842021/wiki_isoseq_SA3.2/igv_snapshot_collapse_example1.png">![](https://dl.dropboxusercontent.com/u/47842021/wiki_isoseq_SA3.2/igv_snapshot_collapse_example1.png)</a>

The naming system for the post-collapse isoform is `PB.<loci_index>.<isoform_index>`. Each locus consists of a strand-specific locus with isoforms that overlap by at least 1 bp. So `PB.11.1` and `PB.11.2` means this locus has two isoforms. 

<a name="collapse1"/>

## Collapse redundant isoforms (no genome)

If you do not have a reference genome, please look at the [tutorial here for using either CD-HIT or Cogent for collapse](https://github.com/Magdoll/cDNA_Cupcake/wiki/Tutorial:-Collapse-redundant-isoforms-without-genome).


<a name="count"/>

## Obtain associated count information

The usage for obtaining count information after collapse is:
```
usage: Get abundance/read stat information after running collapse script.
       [-h] collapse_prefix cluster_report
```

Now that we have unique isoforms, we can go back and retrieve the number of associated FL and nFL counts. To get this information, we need [cluster_report.csv](https://github.com/Magdoll/cDNA_Cupcake/blob/master/cupcake/test_data/cluster_report.csv). The CSV report tells us every read, full-length (FL) or non-full-length (NonFL), that was associated with each cluster. Note that not every cluster becomes a HQ isoform, and not all HQ isoforms get used into the post-collapse unique isoforms (may be filtered out due to lack of mapping or low identity/coverage), so not all reads will contribute to the unique isoform count information.

Let's run the abundance script:
```
get_abundance_post_collapse.py test.collapsed cluster_report.csv
```

And we get two output. One is the detailed per-read report [test.collapsed.read_stat.txt](https://github.com/Magdoll/cDNA_Cupcake/blob/master/cupcake/test_data/test.collapsed.read_stat.txt). 

The read stat file shows something like this:
```
id  length  is_fl   stat    pbid
movie1/158686/1880_58_CCS    1822    Y   unique  PB.11.1
movie1/85521/1866_55_CCS 1811    Y   unique  PB.11.1
movie1/88901/1842_58_CCS 1784    Y   unique  PB.11.1
movie1/56367/1908_64_CCS 1844    Y   unique  PB.11.1
...
...
movie1/73560/1832_55_CCS 1777    N   ambiguous   PB.2013.1
movie1/73560/1832_55_CCS 1777    N   ambiguous   PB.1313.1
movie1/73560/1832_55_CCS 1777    N   ambiguous   PB.2013.2
movie1/73763/1946_29_CCS 1917    N   unique  PB.664.1
```

Each full-length read is either `unmapped` (not part of the unique isoforms post collapse) or assigned uniquely to an unique isoform `PB.X.Y`. Each non-full-length read can either be `unmapped`, assigned uniquely to an unique isoform, or be `ambiguous`, meaning it mapped to multiple isoforms because it was a subsequence of it.

The next file is [test.collapsed.abundance.txt](https://github.com/Magdoll/cDNA_Cupcake/blob/master/cupcake/test_data/test.collapsed.abundance.txt), which aggregates this FL/nFL information into numbers.

```
# -----------------
# Field explanation
# -----------------
# count_fl: Number of associated FL reads
# count_nfl: Number of associated FL + unique nFL reads
# count_nfl_amb: Number of associated FL + unique nFL + weighted ambiguous nFL reads
# norm_fl: count_fl / total number of FL reads
# norm_nfl: count_nfl / total number of FL + unique nFL reads
# norm_nfl_amb: count_nfl_amb / total number of all reads
```

Note that `count_fl` and `norm_fl` gives you absolute and normalized number of FL reads associated with an unique isoform. However, `count_nfl` and `norm_nfl` gives you the absolute and normalized number of FL **and** unique nFL reads associated with an unique isoform. `count_nfl_amb` and `norm_nfl_amb` further adds in ambiguous (multi-mapped) nFL reads, where their contributed is weighted inversely by the number of isoforms they are associated with.

#### What to do if you have older cluster_report.csv and HQ isoforms FASTQ files that are lacking proper prefix?

Note: The expected prefix for your HQ isoforms should be like `i0_ICE_sample03146a|c[cid]/f10p2/123` and the expected cluster_report.csv file should look like:
```
cluster_id,read_id,read_type (FL or NonFL)
i0_ICE_sample03146a|c4,m54026_161015_230744/74318463/31_970_CCS,FL
i0_ICE_sample03146a|c16,m54026_161015_230744/12058759/31_898_CCS,FL
i0_ICE_sample03146a|c16,m54026_161015_230744/72614264/935_61_CCS,FL
i0_ICE_sample03146a|c16,m54026_161015_230744/54395715/911_54_CCS,FL
```

If you have an older version of Iso-Seq/ToFU run that is lacking the prefix and only has the `c[cid]`, you can modify collapsed result and cluster_report.csv as below:

```
$ mkdir modified/
$ cd modified/
$ cp -rf ../hq_isoforms.fastq.no5merge.collapsed* .
$ cp ../cluster_report.csv
$ sed -i 's/c/i0_HQ_sample1|c/g' hq_isoforms.fastq.no5merge.collapsed.group.txt 
$ head -n 1 cluster_report.csv >> test.csv
$ sed -n '1!p' cluster_report.csv |sed 's/c/i0_ICE_sample1|c/' >> test.csv
$ mv test.csv cluster_report.csv
```


<a name="barcode"/>

## Obtain associated count information by barcode

If you barcoded your samples and ran IsoSeq with the barcodes pooled (which the default case in SMRTAnalysis), you can get the per-barcode counts for each isoform in a similar way you obtained the total counts for each isoform.

After running the collapse step, run the `get_counts_by_barcode.py` script while providing the collapse prefix, the classify output CSV and the cluster output CSV:

```
bash-4.1$ get_counts_by_barcode.py --help
usage: get_counts_by_barcode.py [-h] collapse_prefix classify_csv cluster_csv

positional arguments:
  collapse_prefix  Collapse prefix (ex: hq_isoforms.fastq.no5merge.collapsed)
  classify_csv     Classify output CSV (ex: classify.primer_info.csv)
  cluster_csv      Cluster output CSV (ex: cluster_report.csv)

optional arguments:
  -h, --help       show this help message and exit
```

For example, run:

```
get_counts_by_barcode.py hq_isoforms.fastq.no5merge.collapsed \
                         isoseq_classify.primer_info.csv \
                         cluster_report.csv
```

The classify output CSV may have slightly different names in different version of SMRTAnalysis, but the content should always look like below. Where `id` is the read ID, and `primer` indicates which barcode the read was identified with. 

```
id,strand,fiveseen,polyAseen,threeseen,fiveend,polyAend,threeend,primer,chimera
m54119_170713_231222/13828310/29_242_CCS,+,1,1,1,29,242,275,5,0
m54119_170713_231222/13828311/30_797_CCS,+,1,1,1,30,797,826,7,0
m54119_170713_231222/13828314/1070_72_CCS,-,1,1,1,31,1029,1060,10,0
```

Note that barcode identification only works for full-length reads, so the output from `get_counts_by_barcode.py` only shows FL counts for each unique isoform. 


<a name="countFL"/>

## Obtain associated count information if mapping FL read

If you mapped FLNC reads instead of HQ isoforms, there is no `cluster_report.csv` and you won't be able to run `get_abundance_post_collapsed.py`. Instead, you can make a "mock" abundance.txt file for the FLNC collapsed result using the Linux commands below. 

Suppose your collapsed output prefix is `out.collapsed.*`. You need to generate the file `output.collapsed.abundance.txt`.

```
echo -e "pbid\tcount_fl" > output.collapsed.abundance.txt
paste <(awk '{print $1}' output.collapsed.group.txt) <(awk -F , '{print NF}' output.collapsed.group.txt ) >> output.collapsed.abundance.txt
```

This will generate an output that has the format:

```
pbid    count_fl
PB.1.1  1
PB.1.2  2
PB.1.3  2
PB.2.1  26
PB.2.2  1
PB.2.3  37
PB.2.4  2
```

which then allows you to run:

```
filter_by_count.py output.collapsed --dun_use_group_count
```




<a name="filtercount"/>

## Filter collapse results by minimum FL count support

The usage for `filter_by_count.py` is:
```
usage: filter_by_count.py 
    [--min_count MIN_COUNT] [--dun_use_group_count] input_prefix
```

Now that we have the collapsed result and the count information associated with each unique isoform, we can further filter out isoforms with low FL count support. Currently, by default (in SA3.2 and up), an HQ isoform (and hence a unique isoform) must have at least 2 or more FL supporting it.

So if we use a minimum of 2 FL counts as a cutoff:
```
filter_by_count.py test.collapsed --min_count=2 --dun_use_group_count
```

We will see that the output files [test.collapsed.min_fl_2.gff](https://github.com/Magdoll/cDNA_Cupcake/blob/master/cupcake/test_data/test.collapsed.min_fl_2.gff), [test.collapsed.min_fl_2.abundance.txt](https://github.com/Magdoll/cDNA_Cupcake/blob/master/cupcake/test_data/test.collapsed.min_fl_2.abundance.txt), and [test.collapsed.min_fl_2.rep.fq](https://github.com/Magdoll/cDNA_Cupcake/blob/master/cupcake/test_data/test.collapsed.min_fl_2.rep.fq) are identical to the original input files. That is because each of the unique isoforms already have at least 2 FL count support. You can try raising `--min_count` to higher cutoffs to see how the results differ.


<a name="filtersubset"/>

## Filter away 5' degraded isoforms

The usage for `filter_away_subset.py` is:
```
usage: filter_away_subset.py [--fuzzy_junction] input_prefix
```

If we revisit the collapsed result for `PB.11.1` and `PB.11.2`, we'll notice that `PB.11.2` actually has the exonic structures as `PB.11.1`, it's just missing some of the 5' exons. 

<a href="https://dl.dropboxusercontent.com/u/47842021/wiki_isoseq_SA3.2/igv_snapshot_collapse_example1.png">![](https://dl.dropboxusercontent.com/u/47842021/wiki_isoseq_SA3.2/igv_snapshot_collapse_example1.png)</a>

Since the Clontech SMARTer cDNA kit used to create the full-length cDNA does not do cap trap, it is possible `PB.11.2` is just a degraded form of `PB.11.1`. In that case, we may wish to filter it away.

Using the output from the last step:
```
filter_away_subset.py test.collapsed.min_fl_2
```

We now obtained output files named [test.collapsed.min_fl_2.filtered.gff](https://github.com/Magdoll/cDNA_Cupcake/blob/master/cupcake/test_data/test.collapsed.min_fl_2.filtered.gff), [test.collapsed.min_fl_2.filtered.abundance.txt](https://github.com/Magdoll/cDNA_Cupcake/blob/master/cupcake/test_data/test.collapsed.min_fl_2.filtered.abundance.txt), and [test.collapsed.min_fl_2.filtered.rep.fq](https://github.com/Magdoll/cDNA_Cupcake/blob/master/cupcake/test_data/test.collapsed.min_fl_2.filtered.rep.fq). 

We can see that the filtered result removes `PB.11.2` and leaves only `PB.11.1`:

<a href="https://dl.dropboxusercontent.com/u/47842021/wiki_isoseq_SA3.2/igv_snapshot_collapse_example2.png">![](https://dl.dropboxusercontent.com/u/47842021/wiki_isoseq_SA3.2/igv_snapshot_collapse_example2.png)</a>

However, real AS events such as exon skipping are preserved:

<a href="https://dl.dropboxusercontent.com/u/47842021/wiki_isoseq_SA3.2/igv_snapshot_collapse_example3.png">![](https://dl.dropboxusercontent.com/u/47842021/wiki_isoseq_SA3.2/igv_snapshot_collapse_example3.png)</a>


<a name="chain"/>

## Chain samples together

Available since: Cupcake v2.4

Test data available in Cupcake at [cupcake/test_data-chaining](https://github.com/Magdoll/cDNA_Cupcake/tree/master/cupcake/test_data/chaining)

If you run multiple Iso-Seq jobs, after mapping them back to the genome and getting the non-redundant, collapsed transcripts, each sample will have its own set of unique IDs, such as `PB.1.1`, `PB.1.2`, `PB.2.1`, and so on.

**NOTE:** Before chaining, you may want to first summarize and scrub splice junctions. See [this tutorial](https://github.com/Magdoll/cDNA_Cupcake/wiki/Summarizing-and-Scrubbing-Splice-Junctions-Across-Samples).

This tutorial shows how to chain samples together to display the correspondence between the different IDs.

You will need to first make a config file:

```shell
SAMPLE=<sample name>;<path>
SAMPLE=<sample name>;<path>

GROUP_FILENAME=touse.group.txt
GFF_FILENAME=touse.gff
COUNT_FILENAME=touse.count.txt
FASTQ_FILENAME=optional.rep.fastq
```

You can add as many `SAMPLE` lines for as many samples as you have. **Note**: Do **not** include blank spaces, semicolons, and other punctuations in the sample names. `<path>` denotes the directory in which the sample output resides.

In each sample `<path>`, the script expects the following three files to exist: `GROUP_FILENAME`, `GFF_FILENAME`, and `COUNT_FILENAME`. If your file names are different, please rename them or change the names in the config file. `FASTQ_FILENAME` is optional.

Full usage is:
```
usage: chain_samples.py [-h] [--fuzzy_junction FUZZY_JUNCTION]
                        [--dun-merge-5-shorter]
                        config_file
                        {norm_fl,norm_nfl,norm_nfl_amb,count_fl,count_nfl,count_nfl_amb}
```

where `--fuzzy_junction` is the maximum number of base differences allowed in junction sites to still be chained together (default is 5 bp). `--dun-merge-5-shorter` will chain a truncated 5' isoform in sample A with a longer, compatible isoform in sample B.

Try running the test data with two sets of params to see the difference:

```
## case 1: treat 5' truncated isoforms as same
chain_samples.py sample.config norm_nfl

## case 2: treat 5' truncated isoforms as different
chain_samples.py sample.config norm_nfl --dun-merge-5-shorter
```

The first command will generate a (chained) set of 2 isoforms. The latter will generate 3. This is because `PB.2.1` in sample A is a truncated form of `PB.2.1` in sample B.

<a name="itchain"/>

## Experimental: Iterative Chaining

Available: NOT in main branch yet. experimentally available in tofu2_v12

NOTE: to use iterative chaining, you must first start with a clean directory. Absolutely nothing besides the config files ('sample.config1', 'sample.config2', etc....). And once you start running them iteratively, you should never delete any files (intermediate files are used as input to the next iteration) or change the order in which you iteratively chain the files.

The way you run iterative chaining is by making a series of config files. Let's say you have 5 samples. We will start with chaining 3 of them, then add the 4th to the result of the first 3, then the 5th result of the first 4. 

To do so, you need to have a series of config files. 

```
# sample.config1

SAMPLE=sample1;path1
SAMPLE=sample2;path2
SAMPLE=sample3;path3

GROUP_FILENAME=touse.group.txt
GFF_FILENAME=touse.gff
COUNT_FILENAME=touse.count.txt
FASTQ_FILENAME=optional.rep.fastq
```

Again, we expect that in `path1/` directory, there will be files `path1/touse.group.txt`, 'path1/touse.gff`, 'path1/touse.count.txt`...and so on.

We will first run this with `chain_samples.py sample.config1 count_nfl`. The intermediate output is `tmp_<sample>.XXX`. You will see tmp files for `sample2` and `sample3` but not `sample1`. DO NOT delete these. We need all of them for "unpacking" the chains as we go on.

The next config file builds up on the last one:

```
# sample.config2

tmpSAMPLE=sample1;path1
tmpSAMPLE=sample2;path2
tmpSAMPLE=sample3;path3
SAMPLE=sample4;path4

GROUP_FILENAME=touse.group.txt
GFF_FILENAME=touse.gff
COUNT_FILENAME=touse.count.txt
FASTQ_FILENAME=optional.rep.fastq
```

It is important that the first three lines from `sample.config1` remain **unchanged** except for the prefix change from `SAMPLE=` to `tmpSAMPLE=`. **Do not change the order of the samples from one config file to another**! Whenever you add a new sample, it must come after the existing samples. Basically we specify that the first 3 samples have already been chained by using the prefix `tmpSAMPLE=`.

Now we run `chain_samples.py sample.config2 count_nfl`. You will see that now we have `tmp_sample4.XXX`.

```
# sample.config3

tmpSAMPLE=sample1;path1
tmpSAMPLE=sample2;path2
tmpSAMPLE=sample3;path3
tmpSAMPLE=sample4;path4
SAMPLE=sample5;path5

GROUP_FILENAME=touse.group.txt
GFF_FILENAME=touse.gff
COUNT_FILENAME=touse.count.txt
FASTQ_FILENAME=optional.rep.fastq
```

Now we run `chain_samples.py sample.config3 count_nfl`. The final results are `tmp_sample5.XXX`, which, by the way, gets copied as `all_samples.chained_XXX` as well. So you can directly use the latest `all_samples.chained_XXX` as your final output.


A few final notes on iterative chaining.

* As good practice, you should keep the `GROUP_FILENAME`, `GFF_FILENAME`, `COUNT_FILENAME`, `FASTQ_FILENAME` configuration the same for all samples.
* Always start with an initially clean directory, with nothing but `sample.config` files.
* When you add on chaining, simply do so by adding more `SAMPLE=` lines after previously chained samples and change the previously chained samples from `SAMPLE=` to `tmpSAMPLE=`. 
* You can add more than one new sample at a time.

To drive home my point, here's a valid config file:

```
# THIS IS A VALID CONFIG
tmpSAMPLE=sample1;path1
tmpSAMPLE=sample4;path4
SAMPLE=sample5;path5
SAMPLE=sample6;path6
SAMPLE=sample7;path7

GROUP_FILENAME=touse.group.txt
GFF_FILENAME=touse.gff
COUNT_FILENAME=touse.count.txt
FASTQ_FILENAME=optional.rep.fastq
```

And here is a invalid config file:

```
# THIS IS NOT A VALID CONFIG. Chained samples must precede all new samples.
tmpSAMPLE=sample1;path1
tmpSAMPLE=sample4;path4
SAMPLE=sample5;path5
tmpSAMPLE=sample6;path6
tmpSAMPLE=sample7;path7

GROUP_FILENAME=touse.group.txt
GFF_FILENAME=touse.gff
COUNT_FILENAME=touse.count.txt
FASTQ_FILENAME=optional.rep.fastq
```

<a name="fusion"/>

## Finding fusion genes

The usage of the script `fusion_finder.py` is pretty much identical to usage of the `collapse_isoforms_by_sam.py` script. 

In fact, `collapse_isoforms_by_sam.py` by default **ignores** chimeric transcripts because it requires that a single continuous alignment has at least 99% coverage. (The 99% threshold can be lowered using the `-c` option.)


```
usage: fusion_finder.py [-h] [--input INPUT] [--fq] -s SAM -o PREFIX
                        [--cluster_report_csv CLUSTER_REPORT_CSV]
                        [--dun-merge-5-shorter] [-c MIN_LOCUS_COVERAGE]
                        [--min_locus_coverage_bp MIN_LOCUS_COVERAGE_BP]
                        [-t MIN_TOTAL_COVERAGE] [-d MIN_DIST_BETWEEN_LOCI]

optional arguments:
  --input INPUT         Input FA/FQ filename
  --fq                  Input is a fastq file (default is fasta)
  -s SAM, --sam SAM     Sorted GMAP SAM filename
  -o PREFIX, --prefix PREFIX
                        Output filename prefix
  --cluster_report_csv CLUSTER_REPORT_CSV
                        cluster_report.csv, optional, if given will generate
                        count info.
  --dun-merge-5-shorter
                        Don't collapse shorter 5' transcripts (default: turned
                        off)
  -c MIN_LOCUS_COVERAGE, --min_locus_coverage MIN_LOCUS_COVERAGE
                        Minimum per-locus coverage in percentage (default:
                        0.05)
  --min_locus_coverage_bp MIN_LOCUS_COVERAGE_BP
                        Minimum per-locus coverage in bp (default: 1 bp)
  -t MIN_TOTAL_COVERAGE, --min_total_coverage MIN_TOTAL_COVERAGE
                        Minimum total coverage (default: 0.99)
  -d MIN_DIST_BETWEEN_LOCI, --min_dist_between_loci MIN_DIST_BETWEEN_LOCI
                        Minimum distance between loci, in bp (default: 10000)
```

The criteria for fusion candidates used in `fusion_finder.py` is currently that a single transcript must:

* Map to **two or more** separate loci
* Each mapped locus must align at least 5% of the transcript
* The combined alignment coverage (over all mapped loci) must be **at least** 99%
* Each mapped locus is **at least** 10 kb apart 

The thresholds (5% mapping, 99% total mapping, 10 kb apart) are rather **ad hoc** to rule out generally low-quality transcripts, junk transcripts, and mismappings. If you have better suggestions for parameter values, please provide them using the [[Issues]] and I could eventually open up the parameter choices. 

#### Example Usage

If you don't already have a SAM alignment, create one using the following commands:

```
minimap2 -ax splice -t 30 -uf --secondary=no -C5 \
   hg38.fa hq_isoforms.fastq > hq_isoforms.fastq.sam

sort -k 3,3 -k 4,4n hq_isoforms.fastq.sam > hq_isoforms.fastq.sorted.sam
```

**IMPORTANT**: You MUST RUN minimap2 with the `--secondary=no` so there are no secondary alignments! 

Next run `fusion_finder.py`:

```
fusion_finder.py --input hq_isoforms.fastq --fq -s hq_isoforms.fastq.sorted.sam \
-o lq_isoforms.fasta.fusion \
--cluster_report_csv cluster_report.csv
```

The output GFF file `hq_isoforms.fasta.fusion.gff` contains the information for fusion candidates. Each candidate will have two or more "fusion components". For example, you may see GFF entries for `PBfusion.1.1`, `PBfusion.1.2`, `PBfusion.2.1`, and `PBfusion.2.2`. The pair (`PBfusion.1.1`, `PBfusion.1.2`) denotes the two fusion component of the transcript `PBfusion.1`. This naming system is a little different from the output of `collapse_isoforms_by_sam.py` where `PB.1.1` and `PB.1.2` mean two separate transcripts mapping to the same locus.

`cluster_report.csv` is optional. You can find this file in your SMRTLink job directory `<jobid>/tasks/pbtranscript.tasks.combine_cluster_bins-0/cluster_report.csv`. If provided, it will generate an abundance file `hq_isoforms.fasta.fusion.abundance.txt`.

<a name="sum"/>

## Summarizing junction and scrubbing junctions across multiple samples

To summarize splice junction information and scrub junctions across multiple samples, see [Summarizing and Scrubbing Splice Junctions Across Samples](https://github.com/Magdoll/cDNA_Cupcake/wiki/Summarizing-and-Scrubbing-Splice-Junctions-Across-Samples). 