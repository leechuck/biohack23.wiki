# My projects at BioHackJP 2023

## Gene expression and phenotypes

* explicitly linking site of gene expression to phenotype
  * use the GTEx dataset from the GXA, contains several tissues that will be useful
  * find phenotypes linked to genes from the HPO database
  * [Map.groovy](../blob/master/Map.groovy) generates output for gene, phenotype, expression level within a tissue

## Knowledge graph for multi-omics data integration

* genes, transcripts, proteins, metabolites as nodes
* interactions as edges
* generate using SPARQL queries