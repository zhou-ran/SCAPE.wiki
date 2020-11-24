

## Inferring pA sites for R2-only datasets


### Downloading datasets

We first download the [PBMC](https://cf.10xgenomics.com/samples/cell-exp/3.0.0/pbmc_1k_v3/) datasets from 10X genomics websites.
```shell

wget https://cf.10xgenomics.com/samples/cell-exp/3.0.0/pbmc_1k_v3/pbmc_1k_v3_possorted_genome_bam.bam

wget https://cf.10xgenomics.com/samples/cell-exp/3.0.0/pbmc_1k_v3/pbmc_1k_v3_possorted_genome_bam.bam.bai

wget https://cf.10xgenomics.com/samples/cell-exp/3.0.0/pbmc_1k_v3/pbmc_1k_v3_filtered_feature_bc_matrix.tar.gz

```

### Prepare 3UTR region

The GRCh38.p12.cr.gtf.gz was download from [Cell Ranger](https://support.10xgenomics.com/single-cell-gene-expression/software/downloads/latest). This will generate a 3UTR bed file.

```shell

python main.py prepare \
--gtf GRCh38.p12.cr.gtf.gz \
--prefix GRCh38

```

### Running SCAPE

The APA expression matrix was stored in `pasite.csv.gz`.

```shell

python main.py apamix \
--bed GRCh38_utr.bed \
--bam pbmc_1k_v3_possorted_genome_bam.bam \
--out pbmc1k/ \
--cores 12 \
--cb barcodes.tsv.gz

```


### Merge multiple results from scRNAseq

if you hava multiple datasets, then run this.

```shell

python script/group_pa.py \
--files pbmc1k_1/pasite.csv.gz,pbmc1k_2/pasite.csv.gz \
--labels pbmc1k_1,pbmc1k_2 \
--outfile collapse_pa.tsv.gz

```

Or if you want to re-group your pA sites by different threshold.

```shell

python script/group_pa.py \
--files pbmc1k_1/pasite.csv.gz \
--labels pbmc1k_1 \
--outfile collapse_pa.tsv.gz \
--group_threshold 200

```
