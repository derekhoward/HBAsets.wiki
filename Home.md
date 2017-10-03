# HBASets project roadmap
We currently run a set of scripts in jupyter notebooks to do the polygenic brain mapping analysis. The goal is to expand and enrich the output of the analysis to provide more context for what the results mean and to simplify the use of the tool by building a simple web-app where users can input their gene sets of interest and query results from a variety of processed reference data sets.
## Short-term:
* Clean up and release notebooks for pre-processing Allen Adult human brain expression data 
* Determine framework for building webapp (Flask, plotly/dash?)
* Build a simple app that take gene set as input and produces results table (AUC, p-values) as output
* Include interactive heatmap, ROC, distribution plots 
* Fetch Allen brain atlas SVGs of relevant neuroanatomy
## Medium-term:
* Parse Allen Atlas SVGs and colour specific brain areas based on stats returned from input gene list
* Parse Allen ontology file and include an interactive tree view so that users can better understand/explore neuroanatomical relationships
* Improve re-annotations of Allen microarray probes to get more matches with potential input gene lists (using MyGene?)
## Long-term:
* Preprocess and integrate more datasets (mouse, non-human primate, RNASeq, etc)
* Develop alternate stats methods
* Ongoing: Look for gold-standard gene lists which can help test methods to ensure robust results (eg: white matter genes)
