Last Updated: 11/08/2016


* <a href="#what">What is Cupcake ToFU?</a>
* <a href="#install">Installing Cupcake ToFU</a>

Using Cupcake ToFU scripts:

* <a href="#collapse">Collapse identical isoforms</a>
* <a href="#count">Obtain associated count information</a>

***

### Python Requirement
* BioPython
* bx-python
* <a href="#install">Installation of the Cupcake repository</a>

<a name="what"/>
### What is Cupcake ToFU?

Cupcake ToFU is a set of supporting scripts for processing Iso-Seq data that have gone through the CCS -> classify -> cluster process. The expected input is HQ (high-quality) isoform sequences, usually with the filename `hq_isoforms.fastq` or `all_quivered.hq.fastq`.

Cupcake ToFU is not Iso-Seq! If you have raw movie files and need access to Iso-Seq, please refer to the [Iso-Seq SA3 wiki](https://github.com/Magdoll/IsoSeq_SA3).

#### Do you need SMRTAnalysis/SMRTLink to run Cupcake ToFU?

No! Cupcake ToFU is not Iso-Seq. It is a set of downstream supporting scripts. You will need to compile and install it, but it only requires other scripts in the same repository and BioPython.

#### How is Cupcake ToFU different from the scripts provided in the old [cDNA_primer](https://github.com/pacificbiosciences/cDNA_primer) repo?

The old [cDNA_primer](https://github.com/pacificbiosciences/cDNA_primer) was designed to work for data coming out of SMRTAnalysis 2.x (SMRTPortal, RS2 data) and is no longer being actively developed. This new set of scripts is designed to work for data coming out of SMRTAnalysis 3.x+ (SMRTLink, Sequel or RS2 P6-C4 data that have been converted to BAM). It is currently in active development.

#### What does Cupcake ToFU scripts do?

Understand that, after running through the Iso-Seq pipeline, you should now have the HQ isoform sequences. Each sequence is assumed to be 
* Full-length (as indicated by presence of cDNA primers)
* High-quality (predicted accuracy by default is >= 99%)
* Supported by 2 or more FL reads (unless you changed the default or are using older versions).

But it is possible that **some sequences represent identical/redundant isoforms**, so the number of sequences in `hq_isoforms.fastq` is not necessarily an accurate estimate of the number of unique isoforms. There are two main reasons for this:
* Clustering algorithm (ICE) tradeoff between sensitivity and specificity. 
* Natural 5' degradation in RNA. 

So, the recommended next steps are:

1. <a href="https://github.com/PacificBiosciences/cDNA_primer/wiki/Aligner-tutorial:-GMAP,-STAR,-BLAT,-and-BLASR">Map isoforms to reference genome using GMAP or STAR</a>
2. <a href="#collapse">Collapse identical isoforms to obtain final set of unique, full-length, high-quality isoforms</a>
3. <a href="#count">Obtain associated count information for each unique isoform</a>
4. [Robust ORF prediction using ANGEL](https://github.com/PacificBiosciences/ANGEL)
5. Fusion finding -- tutorial to come soon

Cupcake TOFU provides support for step (2), (3), and (5). 


***
 
<a name="install"/>
### Installing Cupcake ToFU

Unlike most of the other scripts in Cupcake (where you can just use it by directly copying the script or adding it to PYTHONPATH), using Cupcake ToFU does require installation. 

The prerequisite for installation is BioPython. You must already have BioPython installed. I also recommend using a Python distribution package like [Anaconda](https://www.continuum.io/why-anaconda) where you can maintain a clean install environment. Or something like pitchfork, if you already had to [install Iso-Seq through pitchfork](https://github.com/pacificbiosciences/pitchfork).

In other words, there are many ways you can install Cupcake ToFU, and none of them should be that difficult! I'm listing several possible scenarios below.

#### Scenario 1: If you already have Anaconda (either because you installed Cogent, ANGEL, or something else)

Anaconda already comes with BioPython. If you already use [Cogent](https://github.com/Magdoll/Cogent) or [ANGEL](https://github.com/PacificBiosciences/ANGEL), you likely already have Anaconda already installed. Then installation Cupcake ToFU is like below:

```
# activate anaconda environment, here I assume it's called anaCogent
$ source activate anaCogent
(anaCogent)-bash-4.1$ git clone https://github.com/Magdoll/cDNA_Cupcake.git
(anaCogent)-bash-4.1$ cd cDNA_Cupcake
(anaCogent)-bash-4.1$ python setup.py build
(anaCogent)-bash-4.1$ python setup.py install
```

After installation is complete, confirm the Cupcake ToFU scripts are in your bin:

```
(anaCogent)etseng@mp1306-sge66:~/GitHub/cDNA_Cupcake$ which collapse_isoforms_by_sam.py 
~/anaconda2/envs/anaCogent/bin/collapse_isoforms_by_sam.py
```

I can see that the Cupcake ToFU script `collapse_isoforms_by_sam.py` is now properly put in the Anaconda env bin.


#### Scenario 2: If you already have pitchfork Iso-Seq installed

If you already have [installed Iso-Seq (3.2 version or above) using pitchfork](https://github.com/Magdoll/IsoSeq_SA3nUP/wiki), then you can just install the additional requirement, which is BioPython and bx-python in the pitchfork environment.

```
# activate pitchfork environment (you may not need the module load)
$ module load gcc/4.9.2 git/2.8.3 graphviz
$ module load python/2.7.9
$ bash --init-file ~/pitchfork_ToFU2_dev/setup-env.sh 
# confirm I'm now in the pitchfork environment
$ which python
/home/UNIXHOME/etseng/pitchfork_ToFU2_dev/bin/python
# install biopython and bx-python
$ pip install biopython
$ pip install bx-python
# install Cupcake ToFU
$ git clone https://github.com/Magdoll/cDNA_Cupcake.git
$ cd cDNA_Cupcake
$ python setup.py build
$ python setup.py install
``` 

After installation is complete, confirm the Cupcake ToFU scripts are in your bin:
```
$ which collapse_isoforms_by_sam.py
/home/UNIXHOME/etseng/pitchfork_ToFU2_dev/bin/collapse_isoforms_by_sam.py
```

I can see that the Cupcake ToFU script `collapse_isoforms_by_sam.py` is now properly put in the pitchfork env bin.

<a name="collapse"/>
### Collapse identical isoforms

Test data is available in the [cupcake/tofu/test_data](https://github.com/Magdoll/cDNA_Cupcake/tree/master/cupcake/test_data) subdirectory. The input we will need is [hq_isoforms.fastq](https://github.com/Magdoll/cDNA_Cupcake/blob/master/cupcake/test_data/hq_isoforms.fastq), which is the output from running Iso-Seq. 

I've already provided the aligned, sorted sam file [hq_isoforms.fastq.sorted.sam](https://github.com/Magdoll/cDNA_Cupcake/blob/master/cupcake/test_data/hq_isoforms.fastq.sorted.sam), but in case you want to try it for yourself, the GMAP command is:

```
gmap -D ~/gmap_db/ -d hg38 -f samse -n 0 -t 12 -z sense_force hq_isoforms.fastq > hq_isoforms.fastq.sam
sort -k 3,3 -k 4,4n hq_isoforms.fastq.sam > hq_isoforms.fastq.sorted.sam
```

