Last Updated: 11/05/2021

**NOTE 1: The guidelines on this wiki are constantly evolving. Please check back often for updates! For any issues or bugs, please use [Issues](https://github.com/Magdoll/cDNA_Cupcake/issues) with the title [SingleCell].**

**NOTE 2: You can use this wiki for both single cell (UMI+BC) and non-single cell data that only has UMIs.**

***

1. <a href="#ccs">Generate CCS Reads</a>
1. <a href="#lima"> Detect and Remove 5' and 3' Primers</a>
1. <a href="#umi">Detect UMIs and Cell Barcodes</a>
1. <a href="#refine">Remove PolyA Tail and Artificial Concatemers</a>
1. <a href="#dedup">Cluster Reads by Unique Founder Molecules</a>
1. <a href="#align">Align to Genome</a>
1. <a href="#collapse">Collapse into Unique Transcripts</a>
1. <a href="#sqanti">Compare Against Annotation</a>
1. <a href="#filter">Filter Artifacts</a>
1. <a href="#collate">Process into CSV Report and (optional) UMI/BC Error Correction</a>
1. <a href="#seurat">Producing a Seurat-compatible input from SQANTI3 isoforms</a>
1. <a href="#linkphase">Advanced: linking molecule info to cell type, running IsoPhase, tagging BAMs</a>
***

***

## Prerequisites

* BioPython
* bamtools
* PacBio's [isoseq3](https://github.com/PacificBiosciences/isoseq3), which must be v3.4.0 or later!
* cDNA_Cupcake (this repository)


If you have SMRT Analysis installed, you already isoseq3 (need v3.4.0 and up). Otherwise, I highly recommend using [AnaConda](https://www.anaconda.com/) to install isoseq3 through [pbbioconda](https://github.com/PacificBiosciences/pbbioconda).

The Cupcake scripts for single cell are all in [cDNA_cupcake/singlecell subdirectory](https://github.com/Magdoll/cDNA_Cupcake/tree/master/singlecell) and do **not** require installation. You can execute the scripts directly.

Following is an example of installing BioPython and isoseq3 BioConda, then downloading cDNA_Cupcake:

```
# First, launch Conda environment 
$ source activate anaCogent
(anaCogent)-bash-4.1$

# Install BioPython
(anaCogent)-bash-4.1$ conda install biopython

# Install bamtools and isoseq3
(anaCogent)-bash-4.1$ conda install -c bioconda bamtools    
(anaCogent)-bash-4.1$ conda install -c bioconda isoseq3      

# Download cDNA_Cupcake from GitHub
(anaCogent)-bash-4.1$ git clone https://github.com/Magdoll/cDNA_Cupcake.git

# Installation of cDNA_Cupcake is optional, 
# only if you are doing further processing after mapping to genome
(anaCogent)-bash-4.1$ cd cDNA_Cupcake
(anaCogent)-bash-4.1$ python setup.py build
(anaCogent)-bash-4.1$ python setup.py install
```


## Tutorial

Please first read the official [isoseq3 UMI/BC deduplication documentation](https://isoseq.how/umi/).

For this tutorial, we assume that the UMIs and cell barcodes (BCs) are on the 3' end, between the polyA tail and 3' primer. The UMIs and BCs can be of any length.

![fig3gem](https://github.com/Magdoll/images_public/blob/master/Cupcake_figures/fig10X_3GEM_schema.png?raw=true)


<a name="ccs"/>

### 1. Generate CCS Reads

Generate CCS reads. You can use either SMRT Link, SMRT Analysis, or [CCS through pbbioconda](https://github.com/PacificBiosciences/pbbioconda). Refer to the [ccs for isoseq3](https://isoseq.how/clustering/cli-workflow.html#clr-data-from-sequel--sequel-ii--sequel-iie) section for the latest recommended ccs parameters for Iso-Seq.

The output from running CCS is either a `ccs.bam` or a ConsensusReadSet `ccs.consensusreadset.xml`. Multiple CCS BAMs can be combined into a single ConsensusReadSet dataset using `dataset create`.

<a name="deconcat"/>

### 1.1 Deconcatenate reads

For USER concatenated reads similar to [HIT-scISOseq](https://www.biorxiv.org/content/10.1101/2020.07.27.222349v1.full), we need to deconcatenate reads into their original cDNA sequences. This section will cover sections 2 and 3 of normal processing. If your reads are not concatenated, skip ahead to section 2: <a href="#lima"> Detect and Remove 5' and 3' Primers</a>.

Due to inherent stochasticity in concatemerized molecules, [lima](https://lima.how/) needs to be run twice to account for different potential molecule ends. A `--min-score` of 75 is used to account for degradation on molecule ends.

```
lima --same -m 75 -y 1 --dump-clips ccs.bam primers.fasta output.same.bam
lima --diff -m 75 -y 1 --dump-clips ccs.bam primers.fasta output.diff.bam
```

We deconcatenate the `same` and `diff` `lima` outputs separately:

```
python deconcat.py --method "Jason-10X-3" output.same output.same.deconcat
python deconcat.py --method "Jason-10X-3" output.diff output.diff.deconcat
```

To take the place of `isoseq3 tag`, we have an auxiliary script to extract cell barcodes and UMIs:

```
python extract_UMI_BC_post_deconcat.py \
    -u 12 -b 16 --a3_clip_seq AGA --umi_type A3-10X \
    output.same.deconcat.bam output.same.deconcat >output.same.deconcat.tagged.log
python extract_UMI_BC_post_deconcat.py \
    -u 12 -b 16 --a3_clip_seq AGA --umi_type A3-10X \
    output.diff.deconcat.bam output.diff.deconcat >output.diff.deconcat.tagged.log
```

For further processing, we combine the `same` and `diff` outputs:

```
python combine_same_diff.py \
    -s output.same.deconcat.tagged \
    -d output.diff.deconcat.tagged \
    -o output.combined.flt
```

Proceed to section 4: <a href="#refine">Remove PolyA Tail and Artificial Concatemers</a>.

<a name="lima"/>

### 2. Detect and Remove 5' and 3' Primers

We use the [lima](https://lima.how/) to remove the 5' and 3' cDNA primers. 

Note that the primers **must** contain both the primers and potential 5' overhang. See the example below:


(# 10X 3' library primers)
```
>5p
AAGCAGTGGTATCAACGCAGAGTACATGGG
>3p
AGATCGGAAGAGCGTCGTGTAG
```

(# 10X 5' library primers)
```
>5p
CTACACGACGCTCTTCCGATCT
>3p
GTACTCTGCGTTGATACCACTGCTT
```

The command is:

```
lima --isoseq --dump-clips ccs.bam primers.fasta output.bam
```

The output files are `output.5p--3p.bam`. If you have multiple primer pairs (for example, if you multiplexed the library), please include *all* primer pairs. Note that multiplexing barcodes, which are *known*, are treated differently from single cell barcodes, which are *unknown*.


<a name="umi"/>

### 3. Detect UMIs and Cell Barcodes 

Refer to the [isoseq3 tag](https://isoseq.how/umi/cli-workflow.html#step-3---tag) documentation for the latest usage.

```
isoseq tag output.5p--3p.fl.bam flt.bam --design T-10U-16B
```

where the `--design T-10U-16B` indicates a 10bp UMI and 16bp cell barcode between the polyA tail and the 3' cDNA primer.


<a name="refine"/>

### 4. Remove PolyA Tail and Artificial Concatemers

We use `isoseq3 refine` to remove polyA tail and artificial concatemers:

```
isoseq3 refine flt.bam primers.fasta fltnc.bam --require-polya
```

Now, `flnc.fasta` is the full-length, non-concatemer FASTA file you can use to align back to the genome for analysis!

<a name="dedup"/>

### 5. Cluster Reads by Unique Founder Molecules

Refer to the [isoseq3 dedup](https://isoseq.how/umi/cli-workflow.html#step-5---deduplication) documentation for the latest usage.

```
isoseq dedup fltnc.bam dedup.bam \
   --max-tag-mismatches 1 \
   --max-tag-shift 0
```

The output is `dedup.[bam|fasta]` which can be mapped to the genome for further analysis.

It is highly recommended that you put care into the `--max-tag-mismatches` and `--max-tag-shift` parameters! Refer to the [isoseq3 dedup FAQ](https://isoseq.how/umi/dedup-faq.html) for more details.


Now need to make a dedup CSV file using Cupcake from `dedup.fasta`:

```
python <path_to>/cDNA_Cupcake/singlecell/make_csv_for_dedup.py
```

This generates a `dedup.info.csv`:

| id | UMI | UMIrev | BC | BCrev | length | count | 
| -- | --- | ------ | -- | ----- | ------ | ----- |
molecule/0 | TCGCAGTC | GACTGCGA | TTGCCAATAGCG | CGCTATTGGCAA | 1230 | 2 |
molecule/1 | ACGTCCTA | TAGGACGT | CCCTGTCTTAAC | GTTAAGACAGGG | 1233 | 5 |
molecule/2 | AGTTTTAC | GTAAAACT | GCGCTTAACCTC | GAGGTTAAGCGC | 1171 | 1 |

The reverse complement of the UMIs are BCs are also given because short read-based single cell pipelines usually provide UMIs/BCs in read 2, which would be the opposite orientation of the orientation. For example, in [Dropseq](http://mccarrolllab.org/dropseq/) it would be the `JJJJJJJJJJJJ` portion in `5’–Bead–Linker-TTTTTTTAAGCAGTGGTATCAACGCAGAGTACJJJJJJJJJJJJNNNNNNNNTTTTTTTTTTTTTTTTTTTTTTTTTTTTTT-3’`. In the output file you see later, that would be matched to the Iso-Seq extracted column `BCrev` which is shown in 5'-3' orientation. 



<a name="align"/>

### 6. Align to Genome

Please read the [aligner tutorial](https://github.com/Magdoll/cDNA_Cupcake/wiki/Best-practice-for-aligning-Iso-Seq-to-reference-genome:-minimap2,-deSALT,-GMAP,-STAR,-BLAT) for recommendations. We currently recommend using [minimap2](https://github.com/lh3/minimap2).

```
minimap2 -t 30 -ax splice -uf --secondary=no -C5 \
   hg38.fasta dedup.fasta \
   > dedup.fasta.sam \
  2> dedup.fasta.sam.log
```

<a name="collapse"/>

### 7. Collapse into Unique Transcripts

We use [Cupcake](https://github.com/Magdoll/cDNA_Cupcake/) to collapse the mapped dedup-ed reads into unique transcripts. Read the [Cupcake wiki](https://github.com/Magdoll/cDNA_Cupcake/wiki/Cupcake:-supporting-scripts-for-Iso-Seq-after-clustering-step) for more details on each script.

```
sort -k 3,3 -k 4,4n dedup.fasta.sam > dedup.fasta.sorted.sam
collapse_isoforms_by_sam.py --input dedup.fasta \
      -s dedup.fasta.sorted.sam -c 0.99 -i 0.95 \
      --gen_mol_count
      -o dedup.5merge
```

The `--gen_mol_count` option will produce a `.abundance.txt` file which will give you the unique molecular count for each collapsed isoform. You can further use this in the SQANTI3 step.


<a name="sqanti"/>

### 8. Compare Against Annotation

We will use [SQANTI3](https://github.com/ConesaLab/SQANTI3) to annotate each unique transcript against an annotation. 

To run SQANTI3, you **must** provide a GTF annotation (such as [GENCODE](https://www.gencodegenes.org/human/)) and a reference genome fasta.

```
python sqanti3_qc.py --gtf dedup.5merge.collapsed.gff \
    gencode.annotation.gtf hg38.fa \
    [--fl_count dedup.5merge.collapsed.abundance.txt]
```

The output from SQANTI3 are `dedup.5merge.collapsed_classification.txt`, `dedup.5merge.collapsed_junctions.txt`, and a PDF file `dedup.5merge.collapsed_sqanti_report.pdf`.


<a name="filter"/>

### 9. Filter Artifacts

This step is optional, but I recommend using SQANTI3 filter to remove library artifacts. These are artifacts that can only be detected after mapping back to the genome, including intrapriming (accidental priming off genomic 'A's), RT switching artifacts, and mismapping to non-canonical junctions.

```
python sqanti3_RulesFilter.py \
     dedup.5merge.collapsed_classification.txt \
     dedup.5merge.collapsed_corrected.fasta \
     dedup.5merge.collapsed.gff
```

The output filtered fasta/gff file is `dedup.5merge.collapsed_classification.filtered_lite.[fasta|gff]`.


<a name="collate"/>

### 10. Process into CSV Report and UMI/BC Error Correction

We then use the [Cupcake/singlecell]() scripts to generate a collated CSV file that links each mapped FLNC read to its classified genes and transcripts based on SQANTI3's output:

```
gzip dedup.info.csv.gz

python <path_to>/cDNA_Cupcake/singlecell/collate_FLNC_gene_info.py \
       dedup.5merge.collapsed.group.txt \
       dedup.info.csv.gz \
       dedup.5merge.collapsed_classification.filtered_lite_classification.txt \
       dedup.annotated.csv
```

Following is an example output `dedup.annotated.csv`:

| id | pbid | length | transcript | gene | category | ontarget | ORFgroup | UMI | UMIrev | BC | BCrev | 
| -- | ---- | ------ | ---------- | ---- | -------- | -------- | -------- | --- | ------ | -- | ----- |
| molecule/1359076 | PB.72530.1 | 879 | novel | WASH3P | novel_not_in_catalog | NA | NA | GGTATTCTAAGA | TCTTAGAATACC | TGCCGGATGTATTCCT | AGGAATACATCCGGCA |
| molecule/3250406 | PB.10.8 | 436 | ENST00000624431.2 | FO538757.2 | incomplete-splice_match | NA | NA | AGTGAACATTGC | GCAATGTTCACT | TATCGAGTGTTCTATC | GATAGAACACTCGATA |
| molecule/1830928 | PB.11.2 | 580 | ENST00000488147.1 | WASH7P | incomplete-splice_match | NA | NA | TTCCATTTAGGT | ACCTAAATGGAA | TATGGAGCTCACAGCC | GGCTGTGAGCTCCATA |
| molecule/1869216 | PB.11.2 | 580 | ENST00000488147.1 | WASH7P | incomplete-splice_match | NA | NA | GTCTAGACGGAG | CTCCGTCTAGAC | CCACCTTGATGTACGT | ACGTACATCAAGGTGG |

You can then optionally apply a simple error correction to the UMIs and BCs:

```
python <path_to>/cDNA_Cupcake/singlecell/UMI_BC_error_correct.py \
        dedup.annotated.csv \
        dedup.corrected.csv
```

This adds two additional columns, `UMI_ed` and `BC_ed` to the CSV file. I no longer recommend this step since `isoseq3 dedup` already can [handle mismatches and indels](https://isoseq.how/umi/dedup-faq.html) with `--max-tag-mismatches` and `--max-tag-shift`.

At this point, the output `dedup.annotated.(corrected.)csv` can be imported into tools like R for manipulation. Happy analyzing!

<a name="seurat"/>

### 11. Producing a Seurat-compatible input from SQANTI3 isoforms

After producing an annotated csv file (from either `collate_FLNC_gene_info.py` or `UMI_BC_error_correct.py`) and filtered gtf file from SQANTI3, you can use `make_seurat_input.py` to generate a Seurat-compatible input. This script will make a sparse matrix based on the isoform counts per cell. By default, it will filter out `RPS`, `RPL`, `MT-`, and `novel` genes. These filters can be disabled by using the `--keep_RiboMito` and `--keep_novel` options.

```
python <path_to>/cDNA_Cupcake/singlecell/make_seurat_input.py \
    -i dedup.annotated.(corrected.)csv(.gz) \
    -a dedup.5merge.collapsed_classification.filtered_lite.gtf \
    -o <path_to>/output/
```

`make_seurat_input.py` will generate an output like this:

```
path/to/output
└── isoforms_seurat
    ├── barcodes.tsv
    ├── genes.tsv
    └── matrix.mtx
```

This output can then be loaded into Seurat:
```
pbmc.data = Read10X(data.dir="<path_to>/output/isoforms_seurat")
```

<a name="linkphase"/>

### 12. Advanced: linking molecule info to cell type, running IsoPhase, tagging BAMs

#### (i) Linking molecule info to cell type

If you already have `dedup.annotated.csv.gz` from <a href="#collate"/>the previous step</a> and you also have cell barcode-to-cell type information (say, from matching short read data), which must contain the `BCrev` and `Celltype` columns below (extra columns are ok and will be ignored):

```
# bc_info.csv example
BCrev,Celltype
AAACCCAAGACCAGAC,NA
AAACCCAAGGATCACG,CD4 Memory
AAACCCACAAACACCT,CD16 Mono
AAACCCACAACACTAC,CD4 Memory
```

Then you can add the Celltype column to your annotated CSV file using:

```
python <path_to>/singlecell/link_molecule_to_celltype.py \
    bc_info.csv \
    dedup.annotated.csv.gz \
    dedup.annotated.celltype.csv
```

Note that `dedup.annotated.celltype.csv` will be comma-delimited instead of tab-delimited (since cell types can have spaces, using comma is less prone to processing error later).


| id | pbid | length | transcript | gene | category | ontarget | ORFgroup | UMI | UMIrev | BC | BCrev | Celltype |
| -- | ---- | ------ | ---------- | ---- | -------- | -------- | -------- | --- | ------ | -- | ----- | -------- |
| molecule/1359076 | PB.72530.1 | 879 | novel | WASH3P | novel_not_in_catalog | NA | NA | GGTATTCTAAGA | TCTTAGAATACC | TGCCGGATGTATTCCT | AGGAATACATCCGGCA | CD4 Naive |
| molecule/3250406 | PB.10.8 | 436 | ENST00000624431.2 | FO538757.2 | incomplete-splice_match | NA | NA | AGTGAACATTGC | GCAATGTTCACT | TATCGAGTGTTCTATC | GATAGAACACTCGATA | NA |
| molecule/1830928 | PB.11.2 | 580 | ENST00000488147.1 | WASH7P | incomplete-splice_match | NA | NA | TTCCATTTAGGT | ACCTAAATGGAA | TATGGAGCTCACAGCC | GGCTGTGAGCTCCATA | CD14 Mono |
| molecule/1869216 | PB.11.2 | 580 | ENST00000488147.1 | WASH7P | incomplete-splice_match | NA | NA | GTCTAGACGGAG | CTCCGTCTAGAC | CCACCTTGATGTACGT | ACGTACATCAAGGTGG | CD4 Memory |

This celltype-annotated CSV file can be used to tag BAM files later once we run [IsoPhase](https://github.com/Magdoll/cDNA_Cupcake/wiki/IsoPhase:-Haplotyping-using-Iso-Seq-data).


#### (ii) Running IsoPhase for isoform level phasing

We will first run IsoPhase using the dedup reads and the collapsed results. We will be essentially following the same [IsoPhase](https://github.com/Magdoll/cDNA_Cupcake/wiki/IsoPhase:-Haplotyping-using-Iso-Seq-data) steps as used for bulk Iso-Seq data, except that we do not have a `.read_stat.txt` file that we must convert from the collapsed `.group.txt` from <a href="#collapse">step 7</a>.
 
```
python <path_to>/phasing/utils/convert_group_to_read_stat_file.py \
    dedup.5merge.collapsed.group.txt \
    dedup.5merge.collapsed.read_stat.txt
```

Now we have a `.read_stat.txt` that we can input to IsoPhase. Follow the [IsoPhase tutorial](https://github.com/Magdoll/cDNA_Cupcake/wiki/IsoPhase:-Haplotyping-using-Iso-Seq-data#run) all the way through, which will include commands like below:

```
python <path_to>/phasing/utils/select_loci_to_phase.py \
    hg38.fa \
    dedup.fasta \
    dedup.5merge.collapsed_classification.filtered_lite.gtf \
    dedup.5merge.collapsed.read_stat.txt \
    -c 40
```

where `dedup.5merge.collapsed_classification.filtered_lite.gtf` is the result of running <a href="#filter">SQANTI3 filtering from step 9</a>.

Then move on to [generating IsoPhase commands for each locus and run them](https://github.com/Magdoll/cDNA_Cupcake/wiki/IsoPhase:-Haplotyping-using-Iso-Seq-data#generate-and-run-isophase-commands).

#### (iii) Tagging an aligned BAM file after IsoPhase

Suppose we found a locus that we want to tag both the haplotype information and the cell type information. We would first align the input reads (they're from `dedup.fasta`, but in each folder they would be called `ccs.fasta`) using GMAP or minimap2, then tag the aligned BAM file with information from IsoPhase and the celltype-annotated CSV file from step (i).

```
# going to a locus of interest
cd by_loci/PB.211762_size130

# align the input (dedup reads) to genome to get a BAM file; use GMAP or minimap2
minimap2 -ax splice -uf --secondary=no -C5 hg38.fa ccs.fasta|samtools view -bS|samtools sort > ccs.hg38.sorted.bam

# tag the BAM file
python <path_to>/phasing/utils/tag_bam_post_phasing.py \
    ccs.hg38.sorted.bam \
    phased.partial.cleaned.hap_info.txt \
    ccs.hg38.sorted.tagged.bam \
    --celltype dedup.annotated.celltype.csv

samtools index ccs.hg38.sorted.tagged.bam
```

Now the output `ccs.hg38.sorted.tagged.bam` will contain cell type information using the `XC` tag and the haplotype information using the `RG` tag. 

You can use IGV to visualize by first choosing "Color Alignments by" --> "tag" --> type in "RG". Then "Sort Alignments by" --> "tag" --> type in "XC".

The IGV screenshot will look something like this:

![](https://github.com/Magdoll/images_public/blob/master/Cupcake_figures/isphase_scIsoSeq_bam_tag_example.png?raw=true)