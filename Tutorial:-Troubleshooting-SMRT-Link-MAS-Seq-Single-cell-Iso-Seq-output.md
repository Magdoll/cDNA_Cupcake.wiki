Last Updated: 02/07/2023

This page serves as a supplement guide to troubleshooting SMRT Link Read Segmentation & Single-cell Iso-Seq analysis for using the [MAS-Seq for 10x Single Cell 3' kit](https://www.pacb.com/products-and-services/applications/rna-sequencing/single-cell-rna-sequencing/). Please always refer to [the official SMRT Link documentation](https://www.pacb.com/support/software-downloads/) for the latest documentation. 

## Read Segmentation

Read segmentation de-concatenates HiFi reads into segmented reads (S-reads) based on segmentation adapters using [skera](https://skera.how).

| Metric       |  Explanation  | Typical value | 
| :------------- |:------------- |:-----|
| **Reads**      | Number of HiFi reads | Depends on sequencing yield |
| **S-reads**     | Number of segmented reads | Depends on HiFi read yield and concatenation success |
| **Mean length of S-reads** | Mean RL of S-reads | 600-800bp for 10x cDNA | 
| **Percent of reads with full arrays** | % HiFi reads with full MAS arrays | 85-90% |
| **Mean array size** | Concatenation factor | ~15.xx |

A typical HiFi RL will have a clean peak between 10,000-14,000 bp indicating good array formation and successful enrichment of full arrays.

While the S-read read length should large reflect the original 10x cDNA library size.

