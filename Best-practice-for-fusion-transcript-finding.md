Last Updated: 10/16/2020

This tutorial contains guidelines for finding fusion transcripts. The content below are recommendations and is subject to change at any time. Feedbacks welcome!

## Mapping Transcript to Genome

Different aligners have very different parameters and performance for detecting chimeric mappings. I recommend running multiple aligners (potentially with different parameters) and compare results!

[Tutorial on using GMAP, Minimap2, and deSALT](https://github.com/Magdoll/cDNA_Cupcake/wiki/Best-practice-for-aligning-Iso-Seq-to-reference-genome:-minimap2,-deSALT,-GMAP,-STAR,-BLAT)

For example, here are parameters I tested using GMAP and Minimap2:

```
gmap -D [dir] -d hg38 -f samse -n 0 input.fasta > input.fasta.gmap.sam

minimap2 -ax splice -uf --secondary=no hg38.fa input.fasta > input.fasta.minimap2.sam
```

## Run Fusion Finding script

[Cupcake tutorial on using fusion_finder.py](https://github.com/Magdoll/cDNA_Cupcake/wiki/Cupcake-ToFU:-supporting-scripts-for-Iso-Seq-after-clustering-step#fusion)

Once again, I recommend playing with different parameters on `fusion_finder.py`. Here are some examples:

```
sort -k 3,3 -k 4,4n input.fasta.minimap2.sam > input.fasta.minimap2.sorted.sam

fusion_finder.py --input input.fasta -s input.fasta.minimap2.sorted.sam \
    --cluster_report cluster_report.csv \
     -o output.fusion \
     --min_locus_coverage_bp 500 -d 1000000
```

The output from `fusion_finder.py` will be:
```
output.fusion.gff
output.fusion.rep.fq
output.fusion.abundance.txt
```


## Classify Fusion Genes using SQANTI3

[SQANTI3](https://github.com/ConesaLab/SQANTI3) now supports classifying fusion transcripts. You will need to use the `--is_fusion` parameter.

```
python <path_to>/sqanti3_qc.py output.fusion.gff gencode.v33.annotation.gtf hg38.fa \
  --is_fusion
```

The output from SQANTI3 includes the `.classification.txt` which will tell you which annotated (or novel) genes each component of a fusion maps to.


## Collate Fusion Information and Filtering Candidates

Now that we have SQANTI3 classification we can filter for fusion candidates based on:

* Both genes must be from different genes 
* Both genes must be annotated (based on SQANTI3 classification)

The script usage is below:

```
usage: fusion_collate_info.py [-h] [--total_fl_count TOTAL_FL_COUNT]
                              [--config CONFIG] [--genome GENOME]
                              [--cds_gff CDS_GFF] [--orf_faa ORF_FAA]
                              [--min_fl_count MIN_FL_COUNT]
                              fusion_prefix class_filename genepred_filename
```

The `fusion_prefix` is the output prefix from running `fusion_finder.py`, so it would be `output.fusion` for this example. The classification file is from SQANTI3 output. The reference annotation genePred file is produced automatically when you ran SQANTI3 based on the annotation GTF, it probably has the name `refAnnotation_<output_prefix>.genePred`.

For example, you will run:

```
fusion_collate_info.py output.fusion output.fusion_classification.txt \
      refAnnotation_output.fusion.genePred \
      --genome hg38.fa \
      --orf_faa output.fusion_corrected.faa \
      --cds_gff output.fusion_corrected.gtf.cds.gff 
```

And this will generate an output table that looks like this:

| UniqueID | FusionName | LeftGeneName | LeftGeneID | LeftBreakpoint | LeftFlankingSequence | RightGeneName | RightGeneID | Rig
htBreakpoint | RightFlankingSequence | JunctionSupport | SpanningReads | ReadCountScore | Sequence | LeftORF | RightORF | LeftExonCount | RightExonCount | Le
ftCDSExonCount | RightCDSExonCount |
| PBfusion.1203 | AC118549.1--PSMB1 | AC118549.1 | ENST00000458763.2 | chr1:77683262:- | ggcggcggcgCCTCCCCAAGTGGCCCGTTGCGTCCGAC
CCCGCGTGAAAG | PSMB1 | ENST00000627191.1 | chr6:170549115:- | AGTACTATACTGGCAATTGCTGGAGAAGATTTTGCAATTGTTGCTTCTGA | NA | 2 | 0.483595708184809 | AGGAGCGGG
AGGCGGGGACCCACCTGGAAGCGCCGCGGCGCCGCTATCGAGCTTCCTGCAGCGGTGGCCACCCGAGCAAGTGCCGTGGCGGGGGCGGAGAGCGGCCACGGCGGCGGCGCCTCCCCAAGTGGCCCGTTGCGTCCGAC
CCCGCGTGAAAGTACTATACTGGCAATTGCTGGAGAAGATTTTGCAATTGTTGCTTCTGATACTCGATTGAGTGAAGGGTTTTCAATTCATACGCGGGATAGCCCCAAATGTTACAAATTAACAGACAAAACAGTCA
TTGGATGCAGCGGTTTTCATGGAGACTGTCTTACGCTGACAAAGATTATTGAAGCAAGACTAAAGATGTATAAGCATTCCAATAATAAGGCCATGACTACGGGGGCAATTGCTGCAATGCTGTCTACAATCCTGTAT
TCAAGGCGCTTCTTTCCATACTATGTTTACAACATCATCGGTGGACTTGATGAAGAAGGAAAGGGGGCTGTATACAGCTTTGATCCAGTAGGGTCTTACCAGAGAGACTCCTTCAAGGCTGGAGGCTCAGCAAGTGC
CATGCTACAGCCCCTGCTTGACAACCAGGTTGGTTTTAAGAACATGCAGAATGTGGAGCATGTTCCGCTGTCCTTGGACAGAGCCATGCGGCTGGTGAAAGATGTCTTCATTTCTGCGGCTGAGAGAGATGTGTACA
CTGGGGACGCACTCCGGATCTGCATAGTGACCAAAGAGGGCATCAGGGAGGAAACTGTTTCCTTAAGGAAGGACTGATCTGTGTGCTCTTATCACCAATCAGTTCAGACCTGGTTGATTTTGTACTTTGGAACTGTA
CCTTGGATGGTTTTGTTTATTAAAAGAGAAACCTGAAGG | NA | MYKHSNNKAMTTGAIAAMLSTILYSRRFFPYYVYNIIGGLDEEGKGAVYSFDPVGSYQRDSFKAGGSASAMLQPLLDNQVGFKNMQNVEHVPLS
LDRAMRLVKDVFISAAERDVYTGDALRICIVTKEGIREETVSLRKD | 1 | 5 | 0 | 3 |
