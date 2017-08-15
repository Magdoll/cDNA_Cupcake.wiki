Last Updated: 08/15/2017

This wiki shows scripts used for targeted Iso-Seq analysis.

## Python Requirement

* BioPython
* bx-python

You can install BioPython via `pip install biopython` and bx-python via `pip install bx-python`. It is highly recommended that you do such installations in a virtual environment via [Anaconda](https://www.continuum.io/downloads) or python's own [virtualenv](http://docs.python-guide.org/en/latest/dev/virtualenvs/) to have a clean environment to work with.

## How to set up the scripts

No installation is required. You just download the Cupcake repository from GitHub and add the appropriate paths.

```
$ git clone https://github.com/Magdoll/cDNA_Cupcake.git
$ export PYTHONPATH=$PYTHONPATH:<path_to>/cDNA_Cupcake/sequence
```

To see that you have successfully gotten BioPython, bx-python, and the `sequence/` subdir working, try the following in Python interpreter:

```
$ python
Python 2.7.13 |Anaconda 2.4.1 (64-bit)| (default, Dec 20 2016, 23:09:15) 
>>> import Bio  # testing BioPython
>>> import bx   # testing bx-python
>>> import BED  # testing Cupcake sequence/
```

All of the above should work without error messages.

## List of scripts

## Detailed Documentation

### Calculate on-target rate from SAM alignment + probe BED file

You will need:
1. The input fasta file
2. The aligned SAM file (see GMAP command below)
3. A tab-delimited probe [BED file](https://genome.ucsc.edu/FAQ/FAQformat#format1) with at least the first three columns and an optional 4th column of `<chrom> <start> <end> <gene_name>`. No headers allowed!

You can generate the aligned SAM file using GMAP:
```
gmap -D ~/share/gmap_db_new/ -d hg19 -f samse -n 0 -t 30 -z sense_force \
       isoseq_flnc.fasta \
    > isoseq_flnc.fasta.hg19.sam \
   2> isoseq_flnc.fasta.hg19.sam.log
```

The script usage is:
```
python calc_probe_hit_from_sam.py [BED] [FASTA] [SAM] 
  --start_base {0 or 1}
  --end_base   {0 or 1}
  -o [OUTPUT]
```

Where `--start_base, --end_base` indicates whether the start/end index is 0-based or 1-based.


For example:
```
python <path_to>/cDNA_Cupcake/targeted/calc_probe_hit_from_sam.py \
         my-probes.bed isoseq_flnc.fasta isoseq_flnc.fasta.hg19.sam \
         --start_base 0 --end_base 0 \
         -o isoseq_flnc.fasta.hg19.sam.probe_hit.txt
```

The output file will have the following fields:
```
read_id         : the read ID
read_len        : length of read
is_fl           : by default this is set to 'Y' for now
num_probe       : number of distinct probes overlapped
num_base_overlap: total base of the read that overlaps with a probe
loci            : mapped start-end of the read on the genome
genes           : the 4th column of the probe BED file, if given
```




