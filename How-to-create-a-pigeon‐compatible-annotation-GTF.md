Last updated: 08/23/2023

Pigeon is designed to work for [Gencode annotation](https://www.gencodegenes.org/) GTF file formats. Other GTF formats will need to be modified to work with `pigeon classify`.

The pigeon GTF format requirements are:
 
A tab-delimited 9-column file [GFF/GTF File Format](https://useast.ensembl.org/info/website/upload/gff.html)

* Column 1 must be the chromosome
* Column 2 is ignored
* Column 3 will only be processed if it is gene, transcript, or exon. All other types (e.g. CDS) are ignored.
* Column 4 & 5 are 1-based start/end
* Column 6 & 8 are ignored
* Column 7 is the strand which must be + or - 
* Column 9 is attribute, AKA free text string, but to be properly processed it must contain a minimal of the following, separated by semicolon. Ex: gene_id "ENSG0001"; transcript_id "ENST000A"; gene_name "TP53";
* No extra blank lines at the beginning or end of the file


