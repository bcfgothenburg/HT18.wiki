### Course: HT18 Single-cell tumor biology and tumor heterogeneity (SB00027)
<hr>

[Loupe Cell Browser](https://support.10xgenomics.com/single-cell-gene-expression/software/visualization/latest/what-is-loupe-cell-browser) is a desktop application for Windows and MacOS that allows you to quickly and easily visualize and analyze 10x Chromium™ Single Cell 5′ and 3′ gene expression data. Let's give it a try!

## Dataset

In this practical we will focus on the expression dataset from E18 mouse. The sample contains 9K brain cells. You can find the data on the 10X [homepage](https://support.10xgenomics.com/single-cell-gene-expression/datasets/2.1.0/neuron_9k). 

Download the following from the [GU-box](https://gubox.app.box.com/s/5xa13m4w0dhv5uinh6b47fylysfx1dca):
* cloupe file `neuron_9k_cloupe.cloupe`
* the quality html file `neuron_9k_web_summary.html` and 
* the marker gene annotation `CelltypeMarkers.csv`

To download the software Cloupe click the following [link](https://support.10xgenomics.com/single-cell-gene-expression/software/downloads/latest). 

### Quality Control 

The ``cellranger`` pipeline is a software from 10X that performs the typical pre-processing steps to get to the counts (Quality filtering, mapping and quantification). We will start the analysis from the ``cellranger`` outputs. To make sure that the dataset is of good quality ``cellranger`` outputs a ``html`` file that summarizes the statistics. Have a look at `neuron_9k_web_summary.html`. 

>Q. How many reads mapped in intronic regions?  

>Q. For this sample if you have 20K reads in a cell. How many genes to you expect to detect? 

>Q. How many barcodes have a total amount of 2222 UMIs? 

## Loupe cell browser

The Loupe cell browser is a software that can perform differential expression analyses on precomputed clusters. The ``cellranger`` pipeline produces a ``.cloupe`` file that you can load into the software. Load the ``9K .cloupe`` file into the browser. 

There are two different clustering algorithms that you can choose when running the ``cellranger`` pipeline. The ``graphbased`` and the ``K-means``:
 
* The `graph-based` clustering builds a sparse nearest-neighbor graph. The amount of K (neighbours) are scaled by the total amount of cells. 
* The `K-mean` clustering is instead a clustering method where the user defines the amount of K (clusters). 

>Q. Give an example of a case were you would want to use K-mean clustering over the graph-based. 

Using the ``Significant Genes`` button:

>Q. Which is the most significant gene for cluster 1, globally when using the graph-Based clustering? Hint: display the results as ``Gene Table``

>Q. How many significant genes are there in this analysis when using a threshold of 0.05? Hint: You can export the all genes as a ``csv`` file. 

Maybe you know that two clusters contains two different cell types. In that case a good idea would be to do a local comparison between these two clusters. Do a local comparison based on the graph-based clustering for cluster 1 and cluster 2. 

>Q. Which is the most significant gene in this comparison? 

By using the ``lasso tool`` you can define your own clusters of interest. This might be handy when you know that you have a certain cell type in a not very well defined cluster. Use this tool to create your own cluster of cells, one that you find interesting and run a global analysis of your cluster. 

>Q. Which are your top 3 most significant genes you detected? Google them to see if they can be used as a marker. 

Finally import the file `CelltypeMarkers.csv` which contains a subset of marker genes for mouse brain cells. Click your way to the gene expression and colour the expression by ``Cajal-Retzius cell type`` (Based on the marker gene ``reln``). Use the ``lasso tool`` to capture the cluster. Run a global expression analysis where your ``Cajal-Retzius`` cluster is compared to all other cells. 
 
>Q. Which is your highest expressed gene among your significant genes in your analysis? 

**Great work!**

***
### Home: [Single-cell tumor biology and tumor heterogeneity (SB00027)](https://github.com/bcfgothenburg/HT18/wiki/scRNAseq)
***
_Created by Sanna Abrahamsson_