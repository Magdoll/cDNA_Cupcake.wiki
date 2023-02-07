Last Updated: 02/07/2023

This page serves as a supplement guide to troubleshooting SMRT Link Read Segmentation & Single-cell Iso-Seq analysis for using the [MAS-Seq for 10x Single Cell 3' kit](https://www.pacb.com/products-and-services/applications/rna-sequencing/single-cell-rna-sequencing/). Please always refer to [the official SMRT Link documentation](https://www.pacb.com/support/software-downloads/) for the latest documentation. 

## Read Segmentation

Read segmentation de-concatenates HiFi reads into segmented reads (S-reads) based on segmentation adapters using [skera](https://skera.how).

| Metric       |  Explanation  | Typical value | 
| ------------- |:------------- | : -----|
| Reads      | Number of HiFi reads | Depends on sequencing yield |
| S-reads     | Number of segmented reads | Depends on HiFi read yield and concatenation success |
| Mean length of S-reads | Mean RL of S-reads | Typically 600-800bp for 10x cDNA | 
| Percent of reads with full arrays | % HiFi reads with full MAS arrays | Typically 85-90% |
| Mean array size | Concatenation factor | Typically 15.xx |