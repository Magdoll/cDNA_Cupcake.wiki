Last Updated: 09/02/2016

## Python Requirement

* BioPython

## Test Data

All test data used in this wiki is available in the [annotation/test_data](https://github.com/Magdoll/cDNA_Cupcake/tree/master/annotation/test_data) directory.

All scripts in this directory assume that you are working with Iso-Seq data after it has run through [Iso-Seq cluster](https://github.com/PacificBiosciences/cDNA_primer/wiki/RS_IsoSeq-%28v2.3%29-Tutorial-%232.-Isoform-level-clustering-%28ICE-and-Quiver%29) and [collapsed results to a genome](https://github.com/PacificBiosciences/cDNA_primer/wiki/tofu-Tutorial-(optional).-Removing-redundant-transcripts). It assumes the unique isoform IDs have format like `PB.1.1|chr1:1373734-1375198(-)|i0HQ_Alz|c1485/f9p8/746` like in the example [test.rep.fq](https://github.com/Magdoll/cDNA_Cupcake/blob/master/annotation/test_data/test.rep.fq) FASTQ file. 

## List of Scripts

* <a href="#matchannot">`parse_matchAnnot.py`: Parse matchAnnot results into summary format.</a>
* <a href="#make">`make_file_for_subsampling_from_collapsed.py`: Prepare file for running subsampling (rarefaction curve).</a>
* <a href="#subsample">`subsample.py`: Running subsamping. Results can be plotted with Excel graphics and R, etc.</a>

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
parse_matchAnnot.py test.rep.fq.sorted.sam.matchAnnot.txt
```

The output file is [test.rep.fq.sorted.sam.matchAnnot.txt.parsed.txt](https://github.com/Magdoll/cDNA_Cupcake/blob/master/annotation/test_data/test.rep.fq.sorted.sam.matchAnnot.txt.parsed.txt). 



Requirement: You must have run Iso-Seq cluster and post-processed it with the collapse script to get two files: the unique isoform FASTQ file (ex: [test.fq](https://github.com/Magdoll/cDNA_Cupcake/blob/master/annotation/test_data/test.rep.fq)) and an abundance file (ex: [test.abundance.txt](https://github.com/Magdoll/cDNA_Cupcake/blob/master/annotation/test_data/test.abundance.txt)). 
