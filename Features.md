The pipeline puts together analyses involving several software using a unified input format and customises databases across software, with the ability to collect results from them and add features such as FDRs and graphics with possibility for additional analyses. The other aspect is that software such as MAGENTA and PASCAL could take long time while MAGENTA would normally require a copy for a particular user and run interactively which would vie for resources with other interactive sessions. The pipeline enables them run on noninteractive clusters.

Several flags are notable:

* DEPICT
  * `number_of_threads.` Number of threads used by the Java binary.
  * `p_threshold.` This is to accommodate the suggestion that DEPICT is run twice, for P<=5 x 10<sup>-8</sup> and P<=10<sup>-5</sup>, respectively.
  * `nr_repititions.` This sets the number of random sampling (200) for calculated FDR.
  * `cutoff_type.` This takes value of `fdr_cutoff` or `pvalue_cutoff` for network plot.
  * `pvalue_cutoff.` This sets pvalue cutoff for `cutoff_type`=`pvalue_cutoff` for network plot.
* MAGENTA
  * `min_gs_size.` By default, the mininum number of genes contained in a pathway is five rather than 10 in order to be consistent with other software and  this can be changed to 10 via `min_gs_size` in the script if you intend to use the same threshold.
  * `max_gs_size.` By default, the maximum number of genes contained in a pathway is 2000 but this can be changed as above.
* `collection_only.` If setting to 1, it only collects all available software outputs to form a final Excel file.
* `mp.` If setting to 1 it will regenerate multiple precision P and -log10(P) values from z, which is necessary when |z| is very large and P=0, -log10(P)=infinity.

Moreover, potential downstream analysis such as clustering significant pathways and network of pathways is illustrated with [network.sh](https://github.com/jinghuazhao/PW-pipeline/blob/master/files/network.sh), which performs affinity propagation and k-means clustering as well as generates .csv and .sif formats to be used by software gephi and Cytoscape.

Individual software are briefly described as follows.

1. **MAGENTA**. Segre, et al. (2010) describes how it works:

* DNA variants, e.g. single-nucleotide polymorphisms (SNPs), are mapped onto genes.

* each gene is assigned a gene association score that is a function of its regional SNP association p-values.

* confounding effects on gene association scores are identified and corrected for, without requiring genotype data (enabling use of meta-analyses or other types of GWA studies where only variant association statistics are available).

* a Gene Set Enrichment Analysis (GSEA)-like statistical test is applied to predefined biologically relevant gene sets to
determine whether any of the gene sets are enriched for highly ranked gene association scores compared to randomly sampled
gene sets of identical size from the genome.``

It maps SNPs to genes taking 110 Kb upstream and 40 Kb downstream of each gene as extended boundaries to include regulatory regions. Each gene is then assigned a genetic set (GS) score, which is the P-value of the most significant SNP within the gene’s extended boundaries, corrected for potential confounding factors of physical and genetic properties of genes through a step-wise multiple linear regression.

2. **MAGMA**. It consists of three steps: annotation (`--annotate`), gene analysis-SNP p values (`--pval --gene-annot`), and gene-set analysis (`--gene-results --set-annot`).

The gene-set analysis is divided into two parts.

* a gene analysis is performed to quantify the degree of association each gene has with the phenotype. In addition the
correlations between genes are estimated. These correlations reflect the LD between genes, and are needed in order to
compensate for the dependencies between genes during the gene-set analysis.

* the gene p-values and gene correlation matrix are then used to perform the actual gene-set analysis.

3. **PASCAL**. Gene scores are obtained by aggregating SNP p-values from a GWAS meta-analysis while
correcting for LD using a reference population via the max and sum of chi-squared statistics based on
the most significant SNP and the average association signal across the region, respectively. Gene
sets are based on external databases for reported pathways by combining the scores of genes that
belong to the same pathways. Pathway enrichment of high-scoring (potentially fused) genes is
evaluated using parameter-free procedures (chi-square or empirical score), avoiding any p-value
cut-off inherent to standard binary enrichment tests.

4. **DEPICT**. It is a computational framework for gene prioritization, GSEA and tissue/cell type
enrichment analysis. The GSEA is perfomed by testing whether genes in GWAS-associated loci are
enriched for reconstituted versions of known molecular pathways (jointly referred to as reconstituted
gene sets). The reconstitution is accomplished by identifying genes that are co-regulated with other
genes in a given gene set based on a panel of 77,840 gene expression microarrays. Genes that are
found to be transcriptionally co-regulated with genes from the original gene set are added to the
gene set, which results in the reconstitution. DEPICT also facilitates tissue and cell type
enrichment analyses by testing whether the genes in associated regions are highly expressed in any of
the 209 MeSH annotations for 37,427 microarrays on the Affymetrix U133 Plus 2.0 Array platform.

The `p.adjust` function in `R/stats` can be used to obtain FDRs and count the number of pathways
reaching FDR<=0.05. It implements the so-called Benjamini-Hochberg (BH) procedure, which attempts to
control for expected proportion of false discoveries among the rejected hypotheses (i.e., those with
p values below 0.05) and most powerful for independent tests. The BH procedure for an m number of
tests (pathways) achieves false discovery rate at level α by finding the largest number k such that p
values is no greater than (k/m)α, and declares only those below this threshold as being significant,
https://en.wikipedia.org/wiki/False_discovery_rate.
