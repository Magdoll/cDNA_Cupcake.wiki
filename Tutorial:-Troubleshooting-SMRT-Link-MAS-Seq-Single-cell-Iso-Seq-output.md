Last Updated: 02/07/2023

This page serves as a supplement guide to troubleshooting SMRT Link Read Segmentation & Single-cell Iso-Seq analysis for using the [MAS-Seq for 10x Single Cell 3' kit](https://www.pacb.com/products-and-services/applications/rna-sequencing/single-cell-rna-sequencing/). Please always refer to [the official SMRT Link documentation](https://www.pacb.com/support/software-downloads/) for the latest documentation. 

<a name="seg"/>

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


## Single-cell Iso-Seq, Read Statistics

| Metric       |  Explanation  | Typical value | 
| :------------- |:------------- |:-----|
| **Reads**      | Number of (S-)reads | Depends on sequencing yield |
| **Read Type**  | CCS or SEGMENT | CCS or SEGMENT |
| **Reads with 5' and 3' Primers with extracted UMIs and Barcodes** | FL tagged reads | >95% of reads should be FL tagged | 
| **Non-Concatemer Reads with 5' and 3' Primers and PolyA Tail** | FLNC tagged reads | >90% of reads should be FLNC tagged |
| **FLNC Reads with Valid Barcodes** | FLNC reads matching barcode whitelist | >90% reads should match barcode | 
| **FLNC Reads with Valid Barcodes, corrected** | FLNC reads matching barcode whitelist w correction | >90% reads should match barcode post correction |
| **Reads after Barcode Correction and UMI Deduplication** | Dedup reads | De-duplicated read yield depends on 10x library complexity and PCR duplication rate |


## Single-cell Iso-Seq, Cell Statistics

| Metric       |  Explanation  | Typical value | 
| :------------- |:------------- |:-----|
| **Estimated Number of Cells**      | Number of real cells | Depends on 10x library |
| **Reads in Cells**  | % of reads in real cells | >85% |
| **Mean Reads per Cell**  | mean reads per real cell | Depends on 10x library and read yield |
| **Median UMIs per Cell**  | median UMI per real cell | Depends on 10x library, read yield, and PCR duplication rate |

The number of estimated cells, mean reads/cell and median UMIs/cell are highly dependent on the 10x single cell library and sample complexity. In the case where it is suspected that the cell estimation is incorrect using the default `knee` method for `isoseq3 correct`, the cells can be re-estimated using alternative approach of `percentile` method. Refer to [isoseq.how cell calling](https://isoseq.how/umi/cell-calling.html) for more details.
