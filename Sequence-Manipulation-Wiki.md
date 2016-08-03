Last Updated: 08/03/2016

## Python Requirement
* Biopython

## List of Scripts

* <a href="#sumlen">`get_seq_stats.py`: Summarize length distribution of a FASTA/FASTQ file.</a>
* <a href="#convert">`fa2fq.py` and `fq2fa.py`: Convert between FASTA and FASTQ format.</a>
* <a href="#revcomp">`rev_comp.py`: Reverse complement a sequence from command line.</a>
* <a href="#sort">`sort_fasta_by_len.py`: sort fasta file by length (increasing or decreasing).</a>
* <a href="#get"> `get_seqs_from_list.py`: extract list of sequences given a fasta file and a list of IDs.</a>
* <a href="#errgenome"> `err_correct_w_genome.py`: generate fasta sequences given genome and SAM file.</a>

## Detailed Documentation


<a name="sumlen"/>
#### Summarize sequence lengths in fasta/fastq files

Usage:
```
get_seq_stats.py <fasta_or_fastq_filename>
```

Example:
```
$ get_seq_stats.py test.fa
file type is: fasta
50 sequences
min: 387
max: 7394
avg: 1906.34
Length Breakdown by kb range:
0-1 kb: 17
1-2 kb: 10
2-3 kb: 18
3-4 kb: 3
4-5 kb: 0
5-6 kb: 0
6-7 kb: 0
7-8 kb: 2
```

<a name="convert"/>
#### Convert between fasta and fastq format

Usage:
```
fa2fq.py <fasta_filename>
fq2fa.py <fastq_filename>
```

Example:
```
fa2fq.py test.fasta
fq2fa.py test.fastq
```

<a name="revcomp"/>
#### Reverse complement sequence(s)

Usage:
```
revcomp.py <seq1> [seq2] [seq3] [seq4]
```

Example:
```
$ revcomp.py AAACCT
AGGTTT
$ revcomp.py AAACCT GGCCGAA
AGGTTT
TTCGGCC
```

<a name="sort"/>
#### Sort fasta file by length (increasing or decreasing)

Usage:
```
sort_fasta_by_len.py [-r] <fasta_filename>
```

Example:
```
$ sort_fasta_by_len.py test.fa   (sort by increasing length)
$ sort_fasta_by_len.py -r test.fa  (sort by decreasing length)
```

<a name="get"/>
#### Extract list of sequences given a fasta file and a list of IDs

Usage:
```
get_seqs_from_list.py <fasta_filename> <list_filename>
```

`list_filename` should be a text file where each line is a sequence ID to be found in the fasta file.

Example:
```
get_seqs_from_list.py test.fasta list.fasta > extracted.fasta
```

<a name="errgenome"/>
#### Generate fasta sequences given genome and SAM file

**NOTE**: for this script to properly work (since it depends on other scripts in the same directory), you must add to your PATH variable the `sequence/` subdirectory of the repo. For example:

```
export PATH=$PATH:<path_to_Cupcake>/sequence/
```

Usage:
```
err_correct_w_genome.py <genome_fasta> <SAM_file> <output_fasta_filename>
```

`genome_fasta` should be the genomic fasta file (ex: `hg38.fa`), but note that the program reads the entire genome so it may take a while and you must have enough memory!

`SAM_file` is the SAM alignment file from which to reconstitute your genomic sequences. A common example would be the GMAP SAM output of a PacBio transcriptome dataset. The SAM file does not need to be sorted.

Example (including an example GMAP command to first generate the SAM file):
```
gmap -D /home/gmap_db -d hg38 -f samse -n 0 -t 12 input.fasta > input.fasta.sam 2> input.fasta.sam.log

err_correct_w_genome.py hg38.fa input.fasta.sam input.hg38_corrected.fasta

```
