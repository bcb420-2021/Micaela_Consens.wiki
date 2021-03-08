# March 7th, 2021

Time predicted: 1 hour.

Time taken: 45 min.

## Homework Assignment 2
Use the genelist.txt file as your query set and run a g:profiler enrichment analysis with the following parameters:

Data sources : Reactome, Go biological process, and Wiki pathways
Multiple hypothesis testing - Benjamini hochberg


Answering the following:
1.  What is the top term returned in each data source? 

* Reactome: Immune system

* Go biological process: Immune system

* Wiki pathways: Allograft Rejection
(g:Profiler, 2020)


2. How many genes are in each of the above genesets returned? (hint, in the Detailed results tab of g:profiler results if you click on the arrows next to the stats heading you will be able to see the number of genes in a term, number of genes in your query and number of genes in your query that are also in your term)

* Reactome: Immune system (2116 genes)

* Go biological process: Immune system (2326 genes)

* Wiki pathways: Allograft Rejection (89 genes)
(g:Profiler, 2020)

3. How many genes from our query are found in the above genesets?

* Reactome: Immune system (283 genes overlap)

* Go biological process: Immune system (222 genes overlap)

* Wiki pathways: Allograft Rejection (33 genes overlap)
(g:Profiler, 2020)


4. Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?

* Yes it did change the results, but only for the Reactome and Go biological process:

* Reactome: Immunoregulatory interactions between a Lymphoid and a non-Lymphoid cell (181 genes total, 47 overlap)

* Go biological process: cellular response to interferon-gamma (181 genes total, 48 overlap)

* Wiki pathways:  Allograft Rejection (89 genes total,  33 overlap)
(g:Profiler, 2020)


5. Which of the 4 ovarian cancer expression subtypes do you think this list represents?

* The four ovarian cancer subtypes are mesenchymal, immunoreactive, proliferative, and differentiated (Koshiyama et al., 2017). This list seems to represent immunoreactive.

6. Bonus: The top gene returned for this comparison is TFEC (ensembl gene id:ENSG00000105967). Is it found annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with in g:profiler?

*  TFEC is not found annotated in any of the pathways returned by g:profiler for our query, it is associated with response to stimuli/response to stress in the Go biological process results (g:Profiler, 2020). It is a protein coding gene that encodes a transcription factor and is involved in many cellular processes like survival, growth and differentiation (GeneCards the Human Gene Database, 2020).


## References
1.  GeneCards the Human Gene Database. (2020). TFEC Gene (Protein Coding). Retrieved from https://www.genecards.org/cgi-bin/carddisp.pl?gene=TFEC

2. g:Profiler. (2020, December 15). GProfiler g:GOSt. Retrieved March 8, 2021, from https://biit.cs.ut.ee/gprofiler/gost

2. Koshiyama, M., Matsumura, N., & Konishi, I. (2017). Subtypes of Ovarian Cancer and Ovarian Cancer Screening. Diagnostics (Basel, Switzerland), 7(1), 12. https://doi.org/10.3390/diagnostics7010012
