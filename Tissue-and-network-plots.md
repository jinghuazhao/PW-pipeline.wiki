These are available from DEPICT, though one needs to round some rough edges.

Some attempts have been made to facilitate these:

1. The script [tissue_plot.sh](https://github.com/jinghuazhao/PW-pipeline/blob/master/DEPICT/tissue_plot.sh) accepts the prefix of analysis (`label_for_output_files`) and calls up [tissue_plot.R](https://github.com/jinghuazhao/PW-pipeline/blob/master/DEPICT/tissue_plot.R) to generate plots which could be incorporated more easily into spreadsheet or document.

2. The script [network_plot.py](https://github.com/jinghuazhao/PW-pipeline/blob/master/DEPICT/network_plot.py) is modified on DEPICT distribution for affinity propagation clustering and Cytoscape plots.

3. [network.R](https://github.com/jinghuazhao/PW-pipeline/blob/master/files/network.R) for the clustering at step 2 is implemented which can help with the interpretation when there are a large number of significant pathways. This is again called by [network.sh](https://github.com/jinghuazhao/PW-pipeline/blob/master/files/network.sh).

4. Finally, all the output from geneset analysis, tissue enrichment analysis, affinity propagation clustering can be collected into a spreadsheet with [collect.R](https://github.com/jinghuazhao/PW-pipeline/blob/master/DEPICT/collect.R).