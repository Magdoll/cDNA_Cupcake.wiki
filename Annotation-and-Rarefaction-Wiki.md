Last Updated: 01/19/2019

## Python Requirement

* BioPython

## Test Data

All test data used in this wiki is available in the [annotation/test_data](https://github.com/Magdoll/cDNA_Cupcake/tree/master/annotation/test_data) directory.

All scripts in this directory assume that you are working with Iso-Seq data after it has run through [Iso-Seq cluster](https://github.com/PacificBiosciences/cDNA_primer/wiki/RS_IsoSeq-%28v2.3%29-Tutorial-%232.-Isoform-level-clustering-%28ICE-and-Quiver%29) and [collapsed results to a genome](https://github.com/PacificBiosciences/cDNA_primer/wiki/tofu-Tutorial-(optional).-Removing-redundant-transcripts). It assumes the unique isoform IDs have format like `PB.1.1|chr1:1373734-1375198(-)|i0HQ_Alz|c1485/f9p8/746` like in the example [test.rep.fq](https://github.com/Magdoll/cDNA_Cupcake/blob/master/annotation/test_data/test.rep.fq) FASTQ file. 

 

## List of Scripts

* <a href="#matchannot">`parse_matchAnnot.py`: Parse matchAnnot results into summary format.</a>
* <a href="#make">`make_file_for_subsampling_from_collapsed.py`: Prepare file for running subsampling (rarefaction curve).</a>
* <a href="#subsample">`subsample.py`: Running subsamping. Results can be plotted with Excel graphics and R, etc.</a>

* <a href="#flnc">Don't have Iso-Seq cluster output? Making it work with just FLNC reads.</a>

## Detailed Documentation

<a name="matchannot"/>

### Parse matchAnnot results into summary format

Requirement: You must have run Iso-Seq cluster and post-processed it with the collapse script to get the unique isoform FASTQ file (ex: [test.fq](https://github.com/Magdoll/cDNA_Cupcake/blob/master/annotation/test_data/test.rep.fq)).

You should already have [matchAnnot](https://github.com/TomSkelly/matchAnnot) installed according to instructions.

Here we'll first describe an example of running matchAnnot. We will need to make a sorted SAM file first.
```
gmap -D /home/user/gmap_db -d hg38 -f samse -n 0 -t 12 -z sense_force test.fq > test.fq.sam
sort -k 3,3 -k 4,4n test.fq.sam > test.fq.sorted.sam
```

Then we run matchAnnot to compare it against Gencode:
```
matchAnnot.py --gtf=gencode.v25.annotation.gtf test.fq.sorted.sam > \
   test.fq.sorted.sam.matchAnnot.txt
```

You can see the [matchAnnot output here](https://github.com/Magdoll/cDNA_Cupcake/blob/master/annotation/test_data/test.rep.fq.sorted.sam.matchAnnot.txt). For detailed explanation of the output, refer to the matchAnnot GitHub page.

We will now run the parse script to summarize matchAnnot's results. For each input sequence, the script outputs the highest scoring isoform/gene, or says `NA` if no matches were found.

```
parse_matchAnnot.py test.rep.fq test.rep.fq.sorted.sam.matchAnnot.txt
```

The output file is [test.rep.fq.sorted.sam.matchAnnot.txt.parsed.txt](https://github.com/Magdoll/cDNA_Cupcake/blob/master/annotation/test_data/test.rep.fq.sorted.sam.matchAnnot.txt.parsed.txt). 

<a name="make"/>

### Prepare file for subsampling efforts (rarefaction curve drawing)

Requirement: You must have run Iso-Seq cluster and post-processed it with the collapse script to get two files: the unique isoform FASTQ file (ex: [test.fq](https://github.com/Magdoll/cDNA_Cupcake/blob/master/annotation/test_data/test.rep.fq)) and an abundance file (ex: [test.abundance.txt](https://github.com/Magdoll/cDNA_Cupcake/blob/master/annotation/test_data/test.abundance.txt)). 

The subsampling will always be done using the number of full-length (FL) reads associated with each isoform. Therefore, the abundance file must contain the field `count_fl`. 


To prepare the file to run subsampling, use the command below:

```
usage: Make subsample-ready file from ToFU/Iso-Seq collapsed output
       [-i INPUT_PREFIX] [-o OUTPUT_FILENAME] [-m1 MATCHANNOT_PARSED]
       [-m2 SQANTI_CLASS] [--include_single_exons]
```

For example:
```
make_file_for_subsampling_from_collapsed.py -i test -o test.for_subsampling.txt
```

By default, single exons are excluded. If you want to include it, use `--include_single_exons`.

It will automatically look for `test.gff`, `test.abundance.txt` and `test.rep.fq`, so make sure the three files exist.

In addition, the script can also add on the matchAnnot parsed result, should you want to subsample based on the number of known isoforms/genes. 

```
make_file_for_subsampling_from_collapsed.py -i test -o test.for_subsampling.txt \
   -m1 test.rep.fq.sorted.sam.matchAnnot.txt.parsed.txt
```

Or if you have run SQANTI/SQANTI2 and want to use the classified gene/isoform annotation:

```
make_file_for_subsampling_from_collapsed.py -i test -o test.for_subsampling.txt 
   -m2 test.rep.fq.classification.txt
```

The output [test.for_subsampling.txt](https://github.com/Magdoll/cDNA_Cupcake/blob/master/annotation/test_data/test.for_submsampling.txt) will look like this:

```
pbid	pbgene	length	refisoform	refgene	fl_count
PB.1.1	1	746	AURKAIP1-001	AURKAIP1	9
PB.2.1	2	899	GNB1-201	GNB1	3
PB.3.1	3	857	RPL22-001	RPL22	6
PB.4.1	4	880	PARK7-004	PARK7	19
PB.4.2	4	833	PARK7-001	PARK7	2
PB.5.1	5	829	FBXO2-001	FBXO2	3
```

And now we are ready to do subsampling!

<a name="subsample"/>

### Running subsampling to draw rarefaction curves

At a minimum, the input file must have the following fields: `pbid` (must be unique ID), `length` (length of transcript), and `fl_count` (number of FL reads). You can generate the file anyway you prefer, or use the scripts provided above. 

The subsample script usage is:
```
usage: subsample.py [-h] [--by BY] [--iterations ITERATIONS] [--range RANGE]
                    [--min_fl_count MIN_FL_COUNT] [--step STEP]
                    count_filename

positional arguments:
  count_filename

optional arguments:
  -h, --help            show this help message and exit
  --by BY               Unique specifier name(default: id)
  --iterations ITERATIONS
                        Number of iterations (default: 100)
  --range RANGE         Length range (ex: (1000,2000), default None)
  --min_fl_count MIN_FL_COUNT
                        Minimum FL count (default: 1)
  --step STEP           Step size (default: 10000)
``` 

If you don't specify the `--range` option, it will use all the transcripts. For Iso-Seq data which often uses size selection, it is recommended that you plot rarefaction curves for each size bin individually to better understand sampling efforts in different bins. 

We can first subsample by the collapse script gene ID (which is determined solely based on genomic locus overlap) in the 0-1kb range of transcripts:
```
subsample.py --by pbgene --min_fl_count 2 --step 100 --range "(0,1000)" \
  test.for_submsampling.txt  > test.0to1k.by_pbgene.rarefaction.txt
```

The output is [here](https://github.com/Magdoll/cDNA_Cupcake/blob/master/annotation/test_data/test.0to1k.by_pbgene.rarefaction.txt).

Alternatively, we can use matchAnnot's results against Gencode to figure out our sampling efforts on the gene level based on known annotations:
```
subsample.py --by refgene --min_fl_count 2 --step 100 --range "(0,1000)" \
  test.for_submsampling.txt  > test.0to1k.by_refgene.rarefaction.txt
```

The output is [here](https://github.com/Magdoll/cDNA_Cupcake/blob/master/annotation/test_data/test.0to1k.by_refgene.rarefaction.txt).

We can import both results into an excel sheet and easily compare them side-by-side.

For more realistic rarefaction curves, see [Iso-Seq wiki: Simulated rarefaction curves based on real data](https://github.com/PacificBiosciences/cDNA_primer/wiki/Bioinfx-study:-Sampling-depth%3F-Simulated-rarefaction-curves-based-on-real-data).


