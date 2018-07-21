This wiki document contains the following information,

* [Databases](https://github.com/jinghuazhao/PW-pipeline/wiki/Databases)
* [Features](https://github.com/jinghuazhao/PW-pipeline/wiki/Features)
* [Tissue and network plots](https://github.com/jinghuazhao/PW-pipeline/wiki/Tissue-and-network-plots)
* [Result collection](https://github.com/jinghuazhao/PW-pipeline/wiki/Result-collection)

The use of gene list from the analysis can compare to feeding SNPs and their p values from a GWAS into VEGAS2v2 as illustrated with [vegas2v2.sh](https://github.com/jinghuazhao/PW-pipeline/blob/master/vegas2v2.sh) where `interceptBed` utility from the [bedtools](http://bedtools.readthedocs.io/en/latest/) package is used. Note that instead of the 1000Genomes reference provided, we use our own.

Some changes are required for the command-line version of VEGAS2v2 and noted at the of the script. We don't have
experiences with the pathway analysis option from command-line or [https://vegas2.qimrberghofer.edu.au/](https://vegas2.qimrberghofer.edu.au/). Nevertheless, as indicated in the original VEGAS paper, Liu et al. (2010),

> If a gene contains only one causal variant, then the inclusion of a large number of nonsignificant markers into the gene-based test will dilute this gene’s significance.

However, more broadly software in [PW-pipeline](https://github.com/jinghuazhao/PW-pipeline) can be used and in terms of LD information PASCAL will be useful.
