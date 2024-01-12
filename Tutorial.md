Welcome to the q2-amr tutorial!

This tutorial will show you how to annotate reads and MAGs with antimicrobial resistance genes (ARGs) from [CARD](https://card.mcmaster.ca/) using the q2-amr plugin. So far the functionalities of the plugin:
* Download the CARD database files with the `fetch-card-db` action.
* Annotate reads with ARGs using the `annotate-reads-card` action.
* Visualize the annotation statistics from reads annotations using the `visualize-annotation-stats` function.
* Annotate MAGs with ARGs using the `annotate-mags-card` action.
* Visualize the annotations from MAGs in a heatmap using the `heatmap` function.


Follow the instructions in the [README](https://github.com/bokulich-lab/q2-amr?tab=readme-ov-file#installation) to install q2-amr.

# Download CARD database

To download the CARD database we can use the `fetch-card-db` action. It automatically downloads  the newest version of the CARD, WildCARD and Kmer databases and does all necessary preprocessing. The CARD and WildCARD databases are combined into a single artifact, while the K-mer database is stored in a separate artifact. The CARD and WildCARD databases are used to annotate reads and MAGs with ARGs. The K-mer database is used to predict the taxonomic origin of ARGs, but this functionality is still in development.

```shell
qiime amr fetch-card-database \
  --output-dir card_database
```

# Annotate reads 

To annotate reads with ARGs from CARD we can use the `annotate-reads-card` action. We can choose from three different alignment tools that should be used. The default and recommended aligner is [KMA](https://bmcbioinformatics.biomedcentral.com/articles/10.1186/s12859-018-2336-6). Per default the action maps reads to the ARG sequences on CARD but they can be additionally mapped to the WildCARD database and/or to three further detection models in CARD.

For this tutorial we will map reads to CARD and additionally to WildCARD with the three further detection models included.

```shell
qiime amr annotate-reads-card \
  --i-reads reads.qza \
  --i-card-db card_database/card_db.qza \
  --p-aligner kma \
  --p-threads 2 \
  --p-include-other-models \
  --p-include-wildcard \
  --output-dir amr_annotation_reads
```

## Plot mapping statistics

To plot the mapping statistics of an `annotate-reads-card` output we can use `visualize-annotate-stats`. It plots the mapped reads per sample and the mapped reads per sample as a percentage of total reads.

```shell
qiime amr visualize-annotation-stats \
  --i-amr-reads-annotation amr_annotation_reads/amr_allele_annotation.qza \
  --o-visualization amr_annotation_reads/mapping_stats.qzv
```


# Annotate MAGs 

To annotate reads with ARGs from CARD we can use the `annotate-mags-card` action. We can choose from two different alignment tools. While [DIAMOND](https://www.nature.com/articles/nmeth.3176) is faster, [BLAST](https://blast.ncbi.nlm.nih.gov/Blast.cgi) is more sensitive. By default, annotations include perfect matches (100% sequence identity) and strict matches (>95% sequence identity). Loose matches (>95% sequence identity) are optional and can be added if preferred.

```shell
qiime amr annotate-mags-card \
  --i-mag mags.qza \
  --i-card-db card_database/card_db.qza \
  --p-alignment-tool BLAST \
  --output-dir amr_annotation_mags
```

## Heatmap

A heatmap can be created from the MAG annotations with the `heatmap` action. As an option, you can choose to cluster samples, genes, or both based on similarity. Alternatively, genes can be organized according to drug class, resistance mechanism, or gene family.

For this tutorial we will organize the genes by drug class.

```shell
qiime amr heatmap \
  --i-amr-annotation amr_annotation_mags/amr_annotations.qza \
  --p-cat drug_class \
  --o-visualization amr_annotation_mags/heatmap.qzv
```

# Taxonomic predictions

_Coming soon._
