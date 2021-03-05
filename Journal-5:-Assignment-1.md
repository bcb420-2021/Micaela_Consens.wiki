# February 6, 2021

Time predicted: 7 hours

Time taken: 15 hours

## Assignment #1 - Data set selection and initial Processing.
### Select an Expression Data Set
Had a problem with this line:

```if(!file.exists('GEOmetadb.sqlite')) getSQLiteFile()```

Needed to directly write:

```getSQLiteFile()```

Then I was able to connect to the database.

UPDATE: Second time I ran the code the first line worked alone.

### Potential Dataset 1

After an hour I found two datasets that interest me. However, they both have caveats. 

The problem with the first dataset I found, which is a human bulk-tissue RNAseq dataset, is that I don't see a clear partition of cases vs. controls (or in the case of this study "never"/"past"/"current" sufferers of PTSD). The GEO number is GSE97356, https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE97356. The design says " 324 human samples; 201 never, 82 current, 41 past with PTSD. Gene expression profiling by high throughput sequencing". So I'm not sure if I should interpret that as Case_1 - Case_200 as never, Case_201- Case_283 as current and Case_284 - Case_324 as past? Asking Prof Isserlin.

UPDATE:  Figured out that if you click on the samples from each of the cases it will let you know in the characteristics of the sample whether the sample is from past/current/never PTSD for the first dataset. This is an extremely inefficient way to parse the data...

UPDATE:  I can see the past/never/current specification in the bulk-tissue RNAseq when I download the file using ```gse <- getGEO("GSE97356",GSEMatrix=FALSE)``` looking at each gse.

But when I download the supplementary file: using
```sfiles <- getGEOSuppFiles('GSE97356')``` it says:

```trying URL 'https://ftp.ncbi.nlm.nih.gov/geo/series/GSE97nnn/GSE97356/suppl//GSE97356_RawCounts.csv.gz?tool=geoquery' Content type 'application/x-gzip' length 8817113 bytes (8.4 MB) downloaded 8.4 MB```

.... but then sfiles is just one row by 7 columns. 
Even though if I use the link I can download the file easily.



UPDATE: try:

``` b2 = read.delim(fnames[1],header=TRUE)```
```fnames = rownames(sfiles)```
```b2 = read.delim(fnames[1],header=TRUE,sep = ",")```



### Potential Dataset 2

In regards to the second dataset I found, it's a single cell RNAseq dataset, and we were discouraged from using these because the processing would be a lot for our home computers. However, I've worked a lot with bulk-tissue RNAseq and am interested in single-cell transcriptomic analysis. The GEO number is GSE16287 and it's found here: https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE162873. I think in this study they took ES from AD cases and controls and differentiated them into neurons and sequenced them. This looks super interesting, and as I'm currently writing a paper looking at cell type proportion changes in bulk-tissue RNAseq in AD patients this would be a really cool way to explore the research from a different medium. Going to ask Prof Isserlin if I can do a single-cell analysis.

### Final Dataset Selection 

I ended up choosing GSE97356, https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE97356.
I had to parse the metainfo specifications for past/never/current PTSD diagnosis from the gse object ( using ```gse <- getGEO("GSE97356",GSEMatrix=FALSE)``` but it wasn't too complicated.

### Work On It

The biggest struggle I had was understanding what to do with the duplicated genes. I took the approach I thought was best but ultimately do not yet fully understand the downstream repercussions of the decision to keep the duplicated gene names and remove the genes with ensembl ids that didn't map to HUGO symbols. 

### Link to A1
https://github.com/bcb420-2021/Micaela_Consens/blob/main/A1.html
