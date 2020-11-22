## Inferring pA sites for pair-end datasets

In this tutorial, we used the datasets from Microwell-seq.

### Prepare datasets

#### 1. Downloading PE scRNAseq(e.g. microwell-seq) datasets

We first download the [bone marrow](https://www.ebi.ac.uk/ena/browser/view/SRR6954503) fastq files from EBI.


```shell

wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR695/003/SRR6954503/SRR6954503_1.fastq.gz

wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR695/003/SRR6954503/SRR6954503_2.fastq.gz

```

#### 2. Prepare 3UTR region

The GRCm38.cr.gtf.gz was download from [Cell Ranger](https://support.10xgenomics.com/single-cell-gene-expression/software/downloads/latest). The gtf from any other source also can be used.

```shell

python main.py prepare \
--gtf GRCm38.cr.gtf.gz \
--prefix GRCm38

```

### Process datasets

There is a snakemake-based [workflow](https://github.com/zhou-ran/workflows/tree/master/DropSeq_processing).

### Running SCAPE

The output file was pasite.csv.gz.

```shell

python main.py apamix \
--bed GRCm38_utr.bed \
--bam pbmc_1k_v3_possorted_genome_bam.bam \
--out pbmc1k/ \
--cores 12 \
--cb barcodes.tsv.gz

```


### Merge multiple results from scRNAseq

```shell

python script/group_pa.py \
pbmc1k_1/pasite.txt,pbmc1k_2/pasite.txt \
pbmc1k_1,pbmc1k_2 \
collapse_pa.txt

```
