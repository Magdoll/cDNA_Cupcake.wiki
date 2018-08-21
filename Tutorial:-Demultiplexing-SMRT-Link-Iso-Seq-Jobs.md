Last Updated: 08/21/2018

DISCLAIMER: ALL CODE AND TUTORIAL IN THIS REPOSITORY IS DEVELOPER WORK AND NOT PACBIO OFFICIAL SOFTWARE. UPDATES AND CHANGES CAN HAPPEN ANYTIME. USE AT YOUR OWN RISK.


This tutorial is for demultiplexing Iso-Seq 1 and Iso-Seq 3 jobs in SMRT Link 6.0. This script will also work with developers version of [Iso-Seq3 following this tutorial](https://github.com/PacificBiosciences/IsoSeq_SA3nUP/wiki/Tutorial:-Installing-and-Running-Iso-Seq-3-using-Conda). The scripts offered below are standalone --- no installation required, however, you will need to have Python and also [BioPython library](http://biopython.org/) installed.


***
* <a href="#job">Identifying the Unix path for your SMRT Link job</a>
* <a href="#noref">Demultiplexing Iso-Seq 1 and Iso-Seq 3 jobs without a reference genome</a>
* <a href="#mapped">Demultiplexing Iso-Seq 1 and Iso-Seq 3 jobs with a reference genome</a>
***


## Prerequisite

* Python (2.7.x)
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


![](https://github.com/Magdoll/images_public/blob/master/smrtlink_screenshots/screenshot_smrtlink_isoseq2_for_path.png)

<a name="noref"/>

## Demultiplexing Iso-Se 1 and Iso-Seq 3 jobs without a reference genome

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
id,primer0,primer1
transcript/7,0,3
HQ_sampleAZxhBguy|cb10997_c4/f5p0/1607,0,5
HQ_sampleAZxhBguy|cb10997_c1/f3p0/1647,3,0
HQ_sampleAZxhBguy|cb10997_c0/f5p0/1596,5,0
HQ_sampleAZxhBguy|cb10361_c5/f6p0/2158,0,6
```

### Providing files directly instead of job dir

Instead of providing a job directory, you can also directly provide the required input files to demultiplex.

```
$ python demux_isoseq_no_genome.py --hq_fastq hq_isoforms.fastq \
    --cluster_csv cluster_report.csv \
    --classify_csv classify_report.csv \
    -o job31256.mapped_fl_count.txt
```

You can either directly identify and symbolically link the files from the unix path:
```
## For IsoSeq1 jobs
$ ln -s <jobdir>/tasks/pbtranscript.tasks.combine_cluster_bins-0/hq_isoforms.fastq hq_isoforms.fastq
$ ln -s <jobdir>/tasks/pbtranscript.tasks.combine_cluster_bins-0/cluster_report.csv cluster_report.csv
$ ln -s <jobdir>/tasks/pbcoretools.tasks.gather_csv-1/file.csv classify_report.csv

## For IsoSeq2 jobs
$ ln -s <jobdir>/tasks/pbtranscript2tools.tasks.collect_polish-0/all_arrowed_hq.fastq hq_isoforms.fastq
$ ln -s <jobdir>/tasks/pbtranscript2tools.tasks.collect_polish-0/report.csv cluster_report.csv
$ ln -s <jobdir>/tasks/pbcoretools.tasks.gather_csv-1/file.csv classify_report.csv
```

Or download through SMRT Link web page:
![](https://github.com/Magdoll/images_public/blob/master/smrtlink_screenshots/screenshot_smrtlink_download_noref.png)

**NOTE:** We've noticed that if you directly click on the "Primer Info" link it results in corrupted files. We suggest instead either copying from the unix path, or right click on the link and choose "Open Link In New Tab". You can also use `wget` which will download the whole file (which is often 100MB+) successfully.

<a name="mapped"/>

## Demultiplexing IsoSeq and IsoSeq2 jobs with a reference genome


If you ran SMRT Link "IsoSeq" or "IsoSeq2" with a reference genome, the demultiplexing script will output the associated full-length CCS read counts for each mapped, unique, isoform. Each isoform will have the ID format `PB.X.Y`.

```
$ ln -s /pbi/dept/secondary/siv/smrtlink/smrtlink-alpha/smrtsuite_170220/userdata/jobs_root/031/031256 job31256
$ python demux_isoseq_with_genome.py -j job31256 -o job31256.mapped_fl_count.txt
```

The associated mapped isoform will be symbolically linked to the current directory as `mapped.fastq`. The mapped GFF file will be linked as `mapped.gff`.

The output will look like:
```
id,primer0,primer1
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
$ python demux_isoseq_with_genome.py --mapped_fastq mapped.fastq \
    --read_stat mapped.read_stat.txt \
    --classify_csv classify_report.csv \
    -o job31256.mapped_fl_count.txt
```

You can either directly identify and symbolically link the files from the unix path:
```
## For IsoSeq1 with mapping jobs
$ ln -s <jobdir>/tasks/pbtranscript.tasks.post_mapping_to_genome-0/output_mapped.gff mapped.gff
$ ln -s <jobdir>/tasks/pbtranscript.tasks.post_mapping_to_genome-0/output_mapped.fastq mapped.fastq
$ ln -s <jobdir>/tasks/pbtranscript.tasks.post_mapping_to_genome-0/output_mapped.no5merge.collapsed.read_stat.txt mapped.read_stat.txt
$ ln -s <jobdir>/tasks/pbcoretools.tasks.gather_csv-1/file.csv classify_report.csv

## For IsoSeq2 with mapping jobs
$ ln -s <jobdir>/tasks/pbtranscript2tools.tasks.post_mapping_to_genome-0/output_mapped.gff mapped.gff
$ ln -s <jobdir>/tasks/pbtranscript2tools.tasks.post_mapping_to_genome-0/output_mapped.fastq mapped.fastq
$ ln -s <jobdir>/tasks/pbtranscript2tools.tasks.post_mapping_to_genome-0/output_mapped.no5merge.collapsed.read_stat.txt mapped.read_stat.txt
$ ln -s <jobdir>/tasks/pbcoretools.tasks.gather_csv-1/file.csv classify_report.csv
```

Or download through SMRT Link web page:
![](https://github.com/Magdoll/images_public/blob/master/smrtlink_screenshots/screenshot_smrtlink_download_mapped.png)

**NOTE:** We've noticed that if you directly click on the "Primer Info" link it results in corrupted files. We suggest instead either copying from the unix path, or right click on the link and choose "Open Link In New Tab". You can also use `wget` which will download the whole file (which is often 100MB+) successfully.
