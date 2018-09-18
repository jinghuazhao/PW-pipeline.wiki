Tissue plots are available from DEPICT, while network plots can also be available for other software in the pipeline.

Some attempts have been made to facilitate these:

**Tissue plots**. The script [tissue_plot.sh](https://github.com/jinghuazhao/PW-pipeline/blob/master/DEPICT/tissue_plot.sh) accepts the prefix of analysis (`label_for_output_files`) and calls up [tissue_plot.R](https://github.com/jinghuazhao/PW-pipeline/blob/master/DEPICT/tissue_plot.R) to generate plots which could be incorporated more easily into spreadsheet or document.
```bash
./tissue_plot.sh BMI
```

**Network plot**. The script [network_plot.py](https://github.com/jinghuazhao/PW-pipeline/blob/master/files/network_plot.py) is modified on DEPICT distribution for affinity propagation clustering and Cytoscape plots. Now we start from a usual DEPICT output (i.e., other than from PW-pipeline),
```bash
export PW_location=/home/jhz22/D/PW-pipeline
export _db=depict
export cutoff_type=fdr
export pvalue_cutoff=0.00001
export oldprefix=/genetics/bin/DEPICT/data/reconstituted_genesets
export prefix=/genetics/bin/DEPICT/data/reconstituted_genesets

function network_plot()
{
     cp $PW_location/files/network_plot*.cfg $PW_location/files/network_plot_CytoscapeStyle_v1.xml .
   # minor changes to network_plot.py are necessary.
     export file_genesetenrichment=${db}_genesetenrichment.txt
     sed -i 's|FILE_GENESETENRICHMENT|'"$file_genesetenrichment"'|g' network_plot.cfg
     sed -i 's|OUTPUT_LABEL|'"$db"'|g' network_plot.cfg
     sed -i 's|CUTOFF_TYPE|'"$cutoff_type"'|g' network_plot.cfg
     sed -i 's|PVALUE_CUTOFF|'"$pvalue_cutoff"'|g' network_plot.cfg
     $PW_location/files/network_plot.py network_plot.cfg
   # The old version requires addtional changes as follows,
   # sed 's/flag_interactive_cytoscape_session/interactive_cytoscape_session/g' network_plot.cfg > network_plot_2015.cfg
   # sed -i 's|output_label: ./'"$db"'|output_label: network_plot_2015/'"$db"'|g' network_plot_2015.cfg
   # $PW_location/files/network_plot_2015.py network_plot_2015.cfg
   # pdftopng -r 300 ${db}_network_diagram.pdf ${db}_network_diagram
   # mv ${db}_network_diagram-000001.png ${db}_network_diagram.png
     sed -i 's|'"$oldprefix"'|'"$prefix"'|g' $PW_location/files/network.sh > network.sh
    ./network.sh depict
}

for trait in BMI height
do
   export db=$trait
   network_plot
done

R -q --no-save<<END
for(trait in c("BMI","height")
{
  f <-read.table(paste0(trait,"_genesetenrichment.txt"),as.is=TRUE,quote="",sep="\t",header=T)
  table(f$False.discovery.rate)
}
END
```
where [network.R](https://github.com/jinghuazhao/PW-pipeline/blob/master/files/network.R), again called by [network.sh](https://github.com/jinghuazhao/PW-pipeline/blob/master/files/network.sh), for the clustering is implemented which can help with the interpretation when there is a large number of significant pathways. Required R packages include `apcluster` and 'splitstackshape' among others. My files in the data/reconstituted_genesets are the following,
```
GPL570-GPL96-GPL1261-GPL1355_term_gene_assignments.txt.gz@
GPL570-GPL96-GPL1261-GPL1355TermGeneZScores-MGI_MF_CC_RT_IW_BP_KEGG_z_z.binary.Coexpression.dat@
GPL570-GPL96-GPL1261-GPL1355TermGeneZScores-MGI_MF_CC_RT_IW_BP_KEGG_z_z.binary.columns.txt@
GPL570-GPL96-GPL1261-GPL1355TermGeneZScores-MGI_MF_CC_RT_IW_BP_KEGG_z_z.binary.dat@
GPL570-GPL96-GPL1261-GPL1355TermGeneZScores-MGI_MF_CC_RT_IW_BP_KEGG_z_z.binary.rows.txt@
GPL570-GPL96-GPL1261-GPL1355TermGeneZScores-MGI_MF_CC_RT_IW_BP_KEGG_z_z.txt.gz@
reconstituted_genesets_150901.binary.Coexpression.dat
reconstituted_genesets_150901.binary.columns.txt
reconstituted_genesets_150901.binary.dat
reconstituted_genesets_150901.binary.rows.txt
reconstituted_genesets_example.txt
reconstituted_genesets_example.txt.Coexpression.dat
```
where @ at the end of files indicates a symbolic link to file at an absolute location. Note that the network analysis requires R package `apcluster` and `splitstackshape`.