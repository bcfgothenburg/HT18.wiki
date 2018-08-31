**_OPTIONAL_**

Adding different types of identifiers to our significant genes help us to use web-based tools, especially when they require a specific identifier (different to the ones we have for instance). You could do this directly at BioMart's webpage, but let's use R this time!

[Here](https://bioconductor.org/packages/release/bioc/vignettes/biomaRt/inst/doc/biomaRt.html) you can find more information on how to use the ``biomaRt`` package.

1. First specify which _BioMart_ database we will be using with the ``useMArt()`` function. In our case select ``ensembl``.

2. Then set the _dataset_ with the ``useDataset()`` function. Specify the ``dataset`` to ``hsapiens_gene_ensembl`` and the ``mart`` to ``ensembl``.

3. Now let's map our Ensembl IDs to their corresponding gene symbol using the ``getBM()`` function. Use the attributes, filters, values and mart arguments. Store the results in an object.

4. Finally, add this information to the results object you used in the previous step. 

You could now save your annotated data!


***
### Home: [Expression analysis RNAseq](https://github.com/bcfgothenburg/HT18/wiki/Expression-analysis-RNAseq)
### Previous: [R RNAseq VII: Results](https://github.com/bcfgothenburg/HT18/wiki/R-RNAseq-VII:-Results) 

