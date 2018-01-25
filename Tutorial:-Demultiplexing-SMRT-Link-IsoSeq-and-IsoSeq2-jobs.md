Last Updated: 01/25/2018

This tutorial is for demultiplexing IsoSeq and IsoSeq2 jobs in SMRT Link 5.1. The scripts offered below are standalone --- no installation required, however you will need to have Python and also [BioPython library](http://biopython.org/) installed.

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

## Identifying the Unix path for your SMRT Link job

You can find the Unix path for your SMRT Link IsoSeq and IsoSeq2 job by going to the "Analysis Overview" page and copying the "Path" value. In this example, the path is `/pbi/dept/secondary/siv/smrtlink/smrtlink-alpha/smrtsuite_170220/userdata/jobs_root/031/031256`.


![](https://github.com/Magdoll/images_public/blob/master/smrtlink_screenshots/screenshot_smrtlink_isoseq2_for_path.png)

## Demultiplexing IsoSeq and IsoSeq2 jobs without a reference genome

If you ran SMRT Link "IsoSeq" or "IsoSeq2" without a reference genome, the demultiplexing script will output the associated full-length CCS read counts for each HQ isoform.

```
$ ln -s /pbi/dept/secondary/siv/smrtlink/smrtlink-alpha/smrtsuite_170220/userdata/jobs_root/031/031256 job31256
$ python demux_isoseq_no_genome.py -j job31256 -o job31256.hq_isoform_fl_count.txt
```

The output `job31256.hq_isoform_fl_count.txt` will show the associated FL count for each HQ isoform:
```
id,primer0,primer1
i0_HQ_MySample|c5/f6p0/878,0,25
i0_HQ_MySample|c34/f4p0/939,0,12
i0_HQ_MySample|c38/f9p0/924,0,17
i0_HQ_MySample|c58/f5p0/798,0,8
i0_HQ_MySample|c66/f5p0/834,0,11
```

