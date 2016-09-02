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
#### Parse matchAnnot results into summary format

Requirement: You must have run 