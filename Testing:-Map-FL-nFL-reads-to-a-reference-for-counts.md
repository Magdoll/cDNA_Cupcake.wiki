Last Updated: 2017/10/25

**THIS IS A TEST WIKI THE CONTENTS OF THIS PAGE IS NOT READY FOR PUBLIC CONSUMPTION**

Steps to re-map FL/nFL reads to a ref. The ref is expected to be unique full-length isoforms (post-collapse, isoform IDs should be `PB.X.Y`, etc).

## Prerequisite
You will need to be in [Cupcake ToFU environment](https://github.com/Magdoll/cDNA_Cupcake/wiki/Cupcake-ToFU:-supporting-scripts-for-Iso-Seq-after-clustering-step). Also install numpy, biopython, Google fire, if you haven't already. If you had previously used Cupcake ToFU you should already have numpy and biopython.

```
export PATH=$PATH:~/anaconda2/bin
source activate anaCogent # or whatever environment name you built earlier

conda install numpy
conda install biopython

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
process_blasr_to_read_stat.py --is_fl flnc.fasta flnc.fasta.blasr flnc.fasta.blasr.txt
process_blasr_to_read_stat.py nfl.fasta nfl.fasta.blasr False nfl.fasta.blasr.txt
```


```
usage: process_blasr_to_read_stat.py [-h] [--is_fl] [--is_pbid]
                                     [--output_mode {w,r,a}]
                                     [--max_missed_qstart MAX_MISSED_QSTART]
                                     [--max_missed_qend MAX_MISSED_QEND]
                                     [--max_missed_rstart MAX_MISSED_RSTART]
                                     [--max_missed_rend MAX_MISSED_REND]
                                     [--ece_penalty ECE_PENALTY]
                                     [--ece_min_len ECE_MIN_LEN]
                                     fasta_filename blasr_filename
                                     output_filename
```

(4) concatenate the FL+nFL BLASR text file and process it to counts

```
cat flnc.fasta.blasr.txt nfl.fasta.blasr.txt > test.blasr.txt
process_read_stats_to_count.py ref.fasta test.blasr.txt test.count.txt
```

The output is `test.count.txt`.


