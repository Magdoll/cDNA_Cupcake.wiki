Last Updated: 06/25/2019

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


## Classify Fusion Genes using SQANTI2

[SQANTI2](https://github.com/Magdoll/SQANTI2/) now supports classifying fusion transcripts. You will need to use the `--is_fusion` parameter.

Note, however, that SQANTI2 *will* re-align the transcripts and if you were using different alignment parameters, the results may differ slightly. You could make a copy of `sqanti_qc2.py` and [modify the aligner options](https://github.com/Magdoll/SQANTI2/blob/master/sqanti_qc2.py#L60) so the results are consistent.

```
python sqanti_qc2.py output.fusion.rep.fq gencode.v29.annotation.gtf hg38.fa \
     --aligner_choice=minimap2 --is_fusion
```

The output from SQANTI2 includes the `.classification.txt` which will tell you which annotated (or novel) genes each component of a fusion maps to.

