# March 21st, 2021

Time predicted: 1 hour.

Time taken: --- hours.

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


## References
1.  
