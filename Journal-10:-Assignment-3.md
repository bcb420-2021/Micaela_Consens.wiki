# April 5th, 2021

Time predicted: 15 hours

Time taken: 14 hours

## Assignment #3

### Non-thresholded Gene set Enrichment Analysis
After completing the homework 3 running a GSEA was straight forward. This part of the assignment ran smoothly and was easy to interpret.

### Visualize your Gene set Enrichment Analysis in Cytoscape
Oh man I had a hard time with this section. The GSEA results no longer return .xls files of up and down regulated genes, it returns .tsv. So when I would scan my GSEA results file to generate an enrichment map it wouldn't recognize the files. I tried converting them myself to .xls and it failed due to string parsing reasons. I had to check: https://github.com/BaderLab/EnrichmentMapApp/issues/432 to find out I had to take the .tsv files and update the "---" characters to "1" and then manually add these .tsvs for up and downregulated genes to the GSEA. After that, I was smooth sailing.


### Dark Matter Analysis
This analysis was really fun but I had to meet with professor isserlin to get a proper understanding of what the benefits of performing this analysis were. I really did like it and it was straightforward. Honestly the biggest issues I had were with cytoscape but it was well worth it for the visualizations I got to see of the networks, so cool.

### Link to A3
https://github.com/bcb420-2021/Micaela_Consens/blob/main/A3Micaela.html
