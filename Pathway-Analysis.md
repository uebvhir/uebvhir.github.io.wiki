# Introduction

This document provides guidelines and examples of the analyses that can be performed on one or more gene lists to help gain biological insight on the results of some type of omics data analysis (e.g. selection of differentially expressed genes). 

Overall these analyses are known as **Pathway Analysis**. Although one could discuss the exact meaning of the term we will keep it and from now on it will be used to describe any analysis based on a list of genes or other molecular features obtained from an omics data analysis.

There is a huge variety of methods and tools for doing pathway analysis. [Khatri (2012)](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1002375) is still a good reference to provide a good comparative overview. We refer the reader to this and similar papers and go straight to the list of recommended tools.

We start providing three recommendations. As it will be seen this does not mean three programs but three approaches that can be undertaken to do a basic pathway analysis from a list of features. As the page progresses we expect to add more examples, more tools, and more explanations.

# Tools for Pathway Analysis

The three approaches described below differ in sophistication and in difficulty. 
* The simplest one is the first that only requires providing a list of genes and going through some web pages. 
* The next one is a protocol described in a recent Nature paper that requires using a variety of programs to be completed. While "intended for biologists" it requires at least some time to learn what each tool does, how to set the parameters and how to interpret the results.
* The last one relies on Bioconductor and R, and as such, it assumes requires some familiarity with the use of R for bioinformatic analysis.

These are the three options described:

1. The most popular pathway databases are The Gene Ontology and Reactome. Each website contains a basic tool to do pathway analysis.
  - The Gene Ontology ([www.geneontology.org]()) provides a form for doing Gene Enrichment Analysis in its front page. Just paste a list of identifiers and press "launch". Simple help is provided by pressing a "?" symbol.
  - The Reactome web site ([www.reactome.org]()) has an option to do data analysis ("Analyze Data") which allow doing a step by step enrichment analysis. Besides the examples contained in the site, one can find a short online tutorial on using this tool in the EMBL web site: [Reactome: Tools for analysis of biological pathways](https://www.ebi.ac.uk/training/online/course/reactome-tools-analysis-biological-pathways).

2. If one wishes to do more complete or sophisticated analysis one can turn to a recently published nature protocol: [Pathway enrichment analysis and visualization of omics data using g:Profiler, GSEA, Cytoscape and EnrichmentMap](https://www.nature.com/articles/s41596-018-0103-9). This protocol shows how to use some publicly available tools for going from basic enrichment analysis to visualization of results and, what is more important to a guided interpretation. The protocol is pay-only but a preprint is available at biorXiv: [Pathway enrichment analysis of -omics data (preprint)](https://www.biorxiv.org/content/biorxiv/early/2017/12/12/232835.full.pdf).

3. Last but not least one can always use state of the art tools available from the [Bioconductor project](http://bioconductor.org). Bioconductor contains many options for doing similar or distinct analyses. In order to avoid getting lost in the myriad of options is the [Clusterprofiler package](https://www.bioconductor.org/packages/release/bioc/vignettes/clusterProfiler/inst/doc/clusterProfiler.html)

