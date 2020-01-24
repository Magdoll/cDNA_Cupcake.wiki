Last Updated: 01/23/2020

DISCLAIMER: ALL CODE AND TUTORIAL IN THIS REPOSITORY IS DEVELOPER WORK AND NOT PACBIO OFFICIAL SOFTWARE. UPDATES AND CHANGES CAN HAPPEN ANYTIME. USE AT YOUR OWN RISK.


This tutorial is for demultiplexing Iso-Seq 1 and Iso-Seq 3 jobs in SMRT Link (6.0 version and up). This script will also work with developers version of [Iso-Seq3 following this tutorial](https://github.com/PacificBiosciences/IsoSeq_SA3nUP/wiki/Tutorial:-Installing-and-Running-Iso-Seq-3-using-Conda). The scripts offered below are standalone --- no installation required, however, you will need to have Python and also [BioPython library](http://biopython.org/) installed.


***
* <a href="#job">Identifying the Unix path for your SMRT Link job</a>
* <a href="#noref">Demultiplexing Iso-Seq 1 and Iso-Seq 3 jobs without a reference genome</a>
* <a href="#mapped">Demultiplexing Iso-Seq 1 and Iso-Seq 3 jobs with a reference genome</a>
* <a href="#demux">Creating demultiplexed GFF and FASTA/FASTQ files after demultiplexing</a>
***


## Prerequisite

* Python (3.7.x)
* [BioPython](http://biopython.org/)

## How to use the scripts

No installation is required. You can directly copy the scripts to your local folder:

```
$ mkdir ~/github
$ cd ~/github/
$ git clone https://github.com/Magdoll/cDNA_Cupcake.git
$ mkdir ~/test_dir/
$ cd ~/test_dir
$ cp ~/github/cDNA_cupcake/post_isoseq_cluster/demux*py .
```

Or add them to your `PATH` variable:

```
$ export PATH=$PATH:~/github/cDNA_cupcake/post_isoseq_cluster/
```

<a name="job"/>

## Identifying the Unix path for your SMRT Link job

You can find the Unix path for your SMRT Link Iso-Seq 1 or Iso-Seq 3 job by going to the "Analysis Overview" page and copying the "Path" value. In this example, the path is `/pbi/dept/secondary/siv/smrtlink/smrtlink-alpha/smrtsuite_170220/userdata/jobs_root/031/031256`.

<a name="noref"/>

## Demultiplexing Iso-Seq 1 and Iso-Seq 3 jobs without a reference genome

If you ran SMRT Link "Iso-Seq 1" or "Iso-Seq 3" without a reference genome, the demultiplexing script will output the associated full-length CCS read counts for each HQ isoform.

```
$ ln -s /pbi/dept/secondary/siv/smrtlink/smrtlink-alpha/smrtsuite_170220/userdata/jobs_root/031/031256 job31256
$ python demux_isoseq_no_genome.py -j job31256 -o job31256.hq_isoform_fl_count.txt
```

The associated HQ isoform will be symbolically linked to the current directory as `hq_isoforms.fastq`.

The output `job31256.hq_isoform_fl_count.txt` will show the associated FL count for each HQ isoform:
```
id,primer0,primer1
i0_HQ_MySample|c5/f6p0/878,0,6
i0_HQ_MySample|c34/f4p0/939,0,4
i0_HQ_MySample|c38/f9p0/924,0,9
i0_HQ_MySample|c58/f5p0/798,0,5
```

For Iso-Seq 3 jobs, the `id` format will be slightly different:
```
id,Clontech_5p--barcode1_3p,Clontech_5p--barcode2_3p
MyRun_HQ_transcript/1,0,3
MyRun_HQ_transcript/4,10,3
MyRun_HQ_transcript/11,3,5
```

### Providing files directly instead of job dir

Instead of providing a job directory, you can also directly provide the required input files to demultiplex.

```
$ python demux_isoseq_no_genome.py --hq_fastq hq_isoforms.fastq \
    --cluster_csv cluster_report.csv \
    --classify_csv classify_report.csv \
    -o job31256.mapped_fl_count.txt
```

For Iso-Seq 1, you can directly identify and symbolically link the files from the unix path. 

```
## For IsoSeq1 jobs
$ ln -s <jobdir>/tasks/pbtranscript.tasks.combine_cluster_bins-0/hq_isoforms.fastq hq_isoforms.fastq
$ ln -s <jobdir>/tasks/pbtranscript.tasks.combine_cluster_bins-0/cluster_report.csv cluster_report.csv
$ ln -s <jobdir>/tasks/pbcoretools.tasks.gather_csv-1/file.csv classify_report.csv
```

Or download through SMRT Link web page:
![](https://github.com/Magdoll/images_public/blob/master/smrtlink_screenshots/screenshot_smrtlink_download_noref.png)

**NOTE:** We've noticed that if you directly click on the "Primer Info" link it results in corrupted files. We suggest instead either copying from the unix path, or right click on the link and choose "Open Link In New Tab". You can also use `wget` which will download the whole file (which is often 100MB+) successfully.


<a name="mapped"/>

## Demultiplexing Iso-Seq 1 and Iso-Seq 3 jobs with a reference genome


If you ran SMRT Link "Iso-Seq 1" or "Iso-Seq 3" with a reference genome, the demultiplexing script will output the associated full-length CCS read counts for each mapped, unique, isoform. Each isoform will have the ID format `PB.X.Y`.

```
$ ln -s /pbi/dept/secondary/siv/smrtlink/smrtlink-alpha/smrtsuite_170220/userdata/jobs_root/031/031256 job31256
$ python demux_isoseq_with_genome.py -j job31256 -o job31256.mapped_fl_count.txt
```

The associated mapped isoform will be symbolically linked to the current directory as `mapped.fastq`. The mapped GFF file will be linked as `mapped.gff`.

The output will look like:
```
id,Clontech_5p--barcode1_3p,Clontech_5p--barcode2_3p
PB.1.2,0,35
PB.2.4,3,1
PB.2.2,0,5
PB.2.3,0,6
PB.2.5,0,3
PB.3.1,0,2
```

### Providing files directly instead of job dir

Instead of providing a job directory, you can also directly provide the required input files to demultiplex.

```
$ python demux_isoseq_with_genome.py --mapped_fafq mapped.fastq \
    --read_stat mapped.read_stat.txt \
    --classify_csv classify_report.csv \
    -o job31256.mapped_fl_count.txt
```

For Iso-Seq 1, you can directly identify and symbolically link the files from the unix path:
```
## For IsoSeq1 with mapping jobs
$ ln -s <jobdir>/tasks/pbtranscript.tasks.post_mapping_to_genome-0/output_mapped.gff mapped.gff
$ ln -s <jobdir>/tasks/pbtranscript.tasks.post_mapping_to_genome-0/output_mapped.fastq mapped.fastq
$ ln -s <jobdir>/tasks/pbtranscript.tasks.post_mapping_to_genome-0/output_mapped.no5merge.collapsed.read_stat.txt mapped.read_stat.txt
$ ln -s <jobdir>/tasks/pbcoretools.tasks.gather_csv-1/file.csv classify_report.csv
```

Or download through SMRT Link web page:
![](https://github.com/Magdoll/images_public/blob/master/smrtlink_screenshots/screenshot_smrtlink_download_mapped.png)

**NOTE:** We've noticed that if you directly click on the "Primer Info" link it results in corrupted files. We suggest instead either copying from the unix path, or right click on the link and choose "Open Link In New Tab". You can also use `wget` which will download the whole file (which is often 100MB+) successfully.


<a name="demux"/>

## Creating demultiplexed GFF and FASTA/FASTQ files after demultiplexing

After you have a demultiplexed FL count file, you can create a demultiplexed GFF (and optionally, FASTA or FASTQ) files for each barcode group.

You can use `demux_by_barcode_groups.py`, providing a mapped SAM file (if you don't already have it, you can always run [minimap2 or GMAP](https://github.com/Magdoll/cDNA_Cupcake/wiki/Best-practice-for-aligning-Iso-Seq-to-reference-genome:-minimap2,-GMAP,-STAR,-BLAT) to create one), the demux FL count file you obtained from running the demux scripts above, and list of tuples (surrounded by double quote) to indicate the grouping of each barcode.

```
usage: demux_by_barcode_groups.py [-h] [--pooled_fastx POOLED_FASTX]
                                  pooled_sam demux_count_file output_prefix
                                  outgroup_dict
```

For example, using the following, each barcode is separated into a different output:

```
python demux_by_barcode_groups.py --pooled_fastx mapped.fastq mapped.fastq.sam mapped_fl_count.txt output_demux 
"('Clontech_5p--barcode1_3p','barcode1'),('Clontech_5p--barcode2_3p','barcode2'),('Clontech_5p--barcode3_3p','barcode3'),('Clontech_5p--barcode4_3p','barcode4')"
```

From this we will get output:

```
output_demux_barcode1_only.gff
output_demux_barcode1_only.fastq
output_demux_barcode2_only.gff
output_demux_barcode2_only.fastq
output_demux_barcode3_only.gff
output_demux_barcode3_only.fastq
output_demux_barcode4_only.gff
output_demux_barcode4_only.fastq
```

Alternatively, say barcode 1 and 2 are actually two samples from the same condition, and barcode 3 and 4 belongs to another condition. We can run:

```
python demux_by_barcode_groups.py --pooled_fastx mapped.fastq mapped.fastq.sam mapped_fl_count.txt output_demux 
"('Clontech_5p--barcode1_3p','ConditionA'),('Clontech_5p--barcode2_3p','ConditionA'),('Clontech_5p--barcode3_3p','ConditionB'),('Clontech_5p--barcode4_3p','ConditionB')"
```

From this we will get output:

```
output_demux_ConditionA_only.gff
output_demux_ConditionA_only.fastq
output_demux_ConditionB_only.gff
output_demux_ConditionB_only.fastq
```
