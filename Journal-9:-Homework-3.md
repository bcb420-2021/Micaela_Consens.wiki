# March 21st, 2021

Time predicted: 1 hour.

Time taken: 1.5 hours (trying to figure out why GenePattern (Reich et al., 2006) kept erroring.)

## Homework Assignment 3
Given the ranked list comparing mesenchymal and immunoreactive ovarian cancer subtypes(mesenchymal genes have positive scores, immunoreactive have negative scores). perform a GSEA preranked analysis using the following parameters:

* mesenchymal vs immuno rank file
* genesets from the baderlab geneset collection from March 1, 2021 containing GO biological process, no IEA and pathways.
* maximum geneset size of 200
* minimum geneset size of 15
* gene set permutation


Answering the following:
1. Explain the reasons for using each of the above parameters.

* The geneset size of 15 and geneset permutation are the default parameters for the GSEA preranked run. The only change is dropping the default 500 maximum genset size to 200. This is because there are many huge pathways that don't offer a lot in terms of annotation, by reducing max gene set size we get more specific and more meaningful results.


2. What is the top gene set returned for the Mesenchymal sub type? What is the top gene set returned for the Immunoreactive subtype? For each of the genesets answer the below questions: 

* What is its pvalue, ES, NES and FDR associated with it.
* How many genes in its leading edge?
* What is the top gene associated with this geneset.


This analysis was run on GenePattern (Reich et al., 2006). It was quite complicated to get it to work and I had several errors (I had to set "Collapse/Remap to gene symbols" to "No Collapse" because  by default it is set to collapse, a parameter that is an artifact of microarray data)

*Mesenchymal*
  * Top gene set returned: HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION%MSIGDB_C2%HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION
  * P-value:  0.0 
  * ES: 0.86	
  * NES: 2.54
  * FDR: 0.0
  * Number of genes in leading edge: 145
  * Top gene associated: FBN1: fibrillin 1

*Immunoreactive*
  * Top gene set returned: HALLMARK_INTERFERON_ALPHA_RESPONSE%MSIGDB_C2%HALLMARK_INTERFERON_ALPHA_RESPONSE
  * P-value: 0.0
  * ES: -0.86		
  * NES:-2.96
  * FDR: 0.0
  * Number of genes in leading edge: 79
  * Top gene associated: PROCR: Protein receptor C

## References
1.  Reich M, Liefeld T, Gould J, Lerner J, Tamayo P, Mesirov JP (2006) GenePattern 2.0 Nature Genetics 38 no. 5 (2006): pp500-501 doi:10.1038/ng0506-500.
