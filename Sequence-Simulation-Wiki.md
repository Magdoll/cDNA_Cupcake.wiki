Last Updated: 05/09/2016

## Python Requirement
* Biopython

## List of Scripts

* <a href="#sim"> `simulate.py`: Simulate error in sequences.</a>

## Detailed Documentation

<a name="sim"/>
#### Simulate error in sequences

Usage:
```
simulate.py [--copy] [--ins] [--del] [--sub] <fasta_filename> <output_prefix>
```

Example:
```
$ simulate.py test.fa test1 --sub 0.2 > test1.sim20percent_err.fasta
$ simulate.py test.fa test1 --copy 3 --sub 0.01 --ins 0.005 --del 0.005 \
      > test1.sim2percent_err.fasta
```