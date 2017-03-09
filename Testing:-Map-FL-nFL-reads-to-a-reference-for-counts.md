Last Updated: 03/09/2017

**THIS IS A TEST WIKI THE CONTENTS OF THIS PAGE IS NOT READY FOR PUBLIC CONSUMPTION**

Steps to re-map FL/nFL reads to a ref. The ref is expected to be unique full-length isoforms (post-collapse, isoform IDs should be `PB.X.Y`, etc).

## Prerequisite
You will need to be in [Cupcake ToFU environment](https://github.com/Magdoll/cDNA_Cupcake/wiki/Cupcake-ToFU:-supporting-scripts-for-Iso-Seq-after-clustering-step). Also install numpy, biopython, Google fire, if you haven't already. If you had previously used Cupcake ToFU you should already have numpy and biopython.

```
export PATH=$PATH:~/anaconda2/bin
source activate anaCogent # or whatever environment name you built earlier

conda install numpy
conda install biopython
pip install fire

cd cDNA_Cupcake
python setup.py build
python setup.py install
```

**NOTE 2: I'm using BLASR from SMRTAnalysis 4.0. Older BLASR use slightly different option names, like `-bestn` instead of `--bestn`.**

(1) Map FLNC fasta to ref using BLASR. We use `--bestn 1` to have only the best hit per FLNC.

```
blasr flnc.fasta ref.fasta --bestn 1 --nCandidates 20 --nproc 30 \
-m 5 --header --minPctSimilarity 90 > flnc.fasta.blasr
```

(2) Map nFL fasta to ref using BLASR. You can manually set `--bestn` to your expectations.

```
blasr nfl.fasta ref.fasta --bestn 100 --nCandidates 200 --nproc 30 \
-m 5 --header --minPctSimilarity 90 > nfl.fasta.blasr
```

(3) Process the BLASR output to a text summary

```
process_blasr_to_read_stat.py flnc.fasta flnc.fasta.blasr True flnc.fasta.blasr.txt
process_blasr_to_read_stat.py nfl.fasta nfl.fasta.blasr False nfl.fasta.blasr.txt
```


```
Usage:       process_blasr_to_read_stat.py --fasta-filename FASTA_FILENAME \
--blasr-filename BLASR_FILENAME --is-fl IS_FL --output-filename OUTPUT_FILENAME \
[--is-pbid IS_PBID] [--output-mode OUTPUT_MODE] \
[--max-missed-qstart MAX_MISSED_QSTART] [--max-missed-qend MAX_MISSED_QEND] \
[--max-missed-5 MAX_MISSED_5] [--max-missed-3 MAX_MISSED_3] \
[--ece-penalty ECE_PENALTY] [--ece-min-len ECE_MIN_LEN]
```

(4) concatenate the FL+nFL BLASR text file and process it to counts

```
cat flnc.fasta.blasr.txt nfl.fasta.blasr.txt > test.blasr.txt
process_read_stats_to_count.py test.blasr.txt test.count.txt
```

The output is `test.count.txt`.


