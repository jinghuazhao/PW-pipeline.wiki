Tissue plots are available from DEPICT, while network plots can also be available for other software in the pipeline.

Some attempts have been made to facilitate these:

1. The script [tissue_plot.sh](https://github.com/jinghuazhao/PW-pipeline/blob/master/DEPICT/tissue_plot.sh) accepts the prefix of analysis (`label_for_output_files`) and calls up [tissue_plot.R](https://github.com/jinghuazhao/PW-pipeline/blob/master/DEPICT/tissue_plot.R) to generate plots which could be incorporated more easily into spreadsheet or document.
```bash
./tissue_plot.sh BMI
```

2. The script [network_plot.py](https://github.com/jinghuazhao/PW-pipeline/blob/master/files/network_plot.py) is modified on DEPICT distribution for affinity propagation clustering and Cytoscape plots.

3. [network.R](https://github.com/jinghuazhao/PW-pipeline/blob/master/files/network.R) for the clustering at step 2 is implemented which can help with the interpretation when there is a large number of significant pathways. This is again called by [network.sh](https://github.com/jinghuazhao/PW-pipeline/blob/master/files/network.sh). Given PW-pipeline, an attempt to hack into the shell script is as follows,
```bash
export PW_location=/home/jhz22/D/PW-pipeline
export db=BMI
sed -i 's|prefix=/genetics/bin/DEPICT/data/reconstituted_genesets|prefix=/genetics/bin/DEPICT/data/reconstituted_genesets|g' $PW_location/files/network.sh > network.sh
./network.sh depict
```

4. Finally, it is possible to invoke codes described at step 2 from a usual DEPICT output (i.e., other than from PW-pipeline), e.g.,
```bash
export PW_location=/home/jhz22/D/PW-pipeline
export cutoff_type=fdr
export pvalue_cutoff=0.00001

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
}

for trait in BMI height
do
   export db=$trait
   network_plot
done

R -q --no-save<<END
f1 <-read.table("BMI_genesetenrichment.txt",as.is=TRUE,quote="",sep="\t",header=T)
f2 <-read.table("height_genesetenrichment.txt",as.is=TRUE,quote="",sep="\t",header=T)

table(f1$False.discovery.rate)
table(f2$False.discovery.rate)
END

```