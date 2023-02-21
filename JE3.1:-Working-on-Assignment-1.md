# Objective 
* Document my process and procedures on Assignment 1

Started: Jan 27. 2023 

Finished: Feb 21, 2023

Time Estimated: 10 hours

Time Spent: ~20 hours

# Running Docker Code

`
docker run -e PASSWORD=changeit --rm \
  -v /Users/annie/Documents/2022\ -\ 2023\ Fall\ Winter/BCB420/Annie_Liu/A1:/home/rstudio/projects \
  -p 8787:8787 \
  risserlin/bcb420-base-image:latest
`

# Procedure
1. Downloaded the GEOmetadb.sqlite on the R server that's running on docker 
2. Played around with the GEO tools 
3. Picked the dataset GSE75011
4. Read the corresponding paper [Transcriptional Profiling of Th2 Cells Identifies Pathogenic Features Associated with Asthma](https://journals.aai.org/jimmunol/article/197/2/655/105721/Transcriptional-Profiling-of-Th2-Cells-Identifies)
4. Cleaned the dataset by filtering using the cpm function from edgeR
5. Plotted the resulting data with boxplots and a density graph 
6. Plotted the MDS plot on the three testing conditions
7. Calculated dispersion only on the testing conditions 
8. Due to the fact that this dataset contained gene names, the package HGNChelper was used to map gene names to HGNC gene names. This column was added to the data.
9. Using the HGNC, AnnotationDbi and org.HS.eg.db were used to retrieve Ensembl IDs based on HGNC symbols
 
# Results 
# Conclusion
# References