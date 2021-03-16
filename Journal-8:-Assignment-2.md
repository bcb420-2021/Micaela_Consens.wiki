# February 6, 2021

Time predicted: 10 hours

Time taken: 11 hours

## Assignment #1 - Data set selection and initial Processing.
### Differential Gene Expression
The main issue I had while trying to run this part of the analysis was how long it took to generate my heatmap. I guess 324 subjects is a lot but it truly took a concerning amount of time and was really annoying to have to rerun after I made any changes. It also later made it really a time-consuming endeavour to knit my HTML. 

I added screenshots of my heatmaps to the data folder on my repo in case they take a really long time to generate. Hopefully this helps. I would not suggest running chunk 24 (right under Differential Gene Expression).

I also was concerned because one of the steps to follow for the analysis threw an error for me:

```
Error in .ebayes(fit = fit, proportion = proportion, stdev.coef.lim = stdev.coef.lim,  : No residual degrees of freedom in linear model fits
```

But the following post made me realize why I was ridiculous for even trying to run the analysis: https://support.bioconductor.org/p/59168/
 
Switching to the EdgeR analysis after reading the "Gene expression associated with PTSD in World Trade Center responders: An RNA sequencing study" paper again also was super helpful as I finally got differentially expressed genes, woo!

### Thresholded over-representation analysis

This honestly went so smoothly compared to the differential gene analysis, thank god. I had some minor questions about what pathway terms meant what, but this was solvable with a simple google search and reading some papers. It was not as mind boggling as debugging R.

### Link to A2
https://github.com/bcb420-2021/Micaela_Consens/blob/main/A2Micaela.html
